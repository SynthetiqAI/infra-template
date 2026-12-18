# Synthetiq infrastructure (template)

A starting point for a Synthetiq BYOI infrastructure repo: config in git, plan on
PR, apply on merge — no stored credentials. Click **Use this template** to create
your own repo, then follow the steps below. Full background:
[CI Integration](https://www.synthetiq.com/docs/platform-docs/deployments/byoi/ci-integration).

## What's here

- `.github/workflows/synthetiq-infra.yml` — plans on pull requests and applies on merge, through the reusable
  [`SynthetiqAI/infra-workflow`](https://github.com/SynthetiqAI/infra-workflow) workflow.
- `.github/workflows/synthetiq-configure.yml` — run once to write your config from the bootstrap stack.
- `package.json` + `.npmrc` — pin `@synthetiq/cli` from the Synthetiq private registry.
- `_infra/` — your config lives here.

## Setup

You need an AWS account for the infrastructure, with access to its console, and a
Synthetiq organization.

1. **Create your repo** from this template (**Use this template**), and add the repo
   secret `SYNTHETIQ_NPM_KEY` (Settings → Secrets and variables → Actions) with your
   organization's npm key from the Synthetiq Console.
2. **Create a service account** in the Synthetiq Console (Settings → Service accounts)
   with the role **CI Provision Apply**.
3. **[Launch the bootstrap stack](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/quickcreate?templateURL=https%3A%2F%2Fsynthetiq-public-artifacts.s3.amazonaws.com%2Fbootstrap%2F3.1.2%2Fbootstrap.json&stackName=synthetiq-bootstrap)** in the AWS account (us-east-1). Pick the VPC
   and three public subnets, enter your GitHub owner, this repo's name and your apps'
   subdomain (such as `apps.yourcompany.com`), and create it. It sets the account up for
   this repo: the GitHub OIDC provider, the `synthetiq-infra-plan` and
   `synthetiq-infra-apply` roles, the subdomain's Route 53 hosted zone, and its
   certificates. It provisions no Synthetiq infrastructure yet.

   While the stack waits on the certificates, point the subdomain at its zone: copy the
   four name servers from Route 53 → Hosted zones → your subdomain, and add them as the
   subdomain's NS records at your DNS provider. The stack finishes once both certificates
   are issued.

   The link is for CLI 3.1.2, the version `package.json` pins; the stack's roles carry
   exactly the permissions that CLI needs. When you bump the pin later, update the
   stack with the template for the new version:
   `https://synthetiq-public-artifacts.s3.amazonaws.com/bootstrap/<version>/bootstrap.json`.
4. **Run Configure Synthetiq** (Actions → Configure Synthetiq → Run workflow) with the
   AWS account id and your Synthetiq organization id, once the stack is
   `CREATE_COMPLETE`. It writes `_infra/synthetiq.yaml` and `_infra/github-ci.json` and
   pushes them on the `synthetiq-config` branch.
5. **Follow the run's summary:** create the Synthetiq trust policy it names for your
   service account (the subject is printed exactly as your organization sends it), then
   open the pull request.
6. **Review the plan** on the pull request, and **merge** it to provision. The apply
   writes your apps' DNS records into the hosted zone.

From then on, change `_infra/synthetiq.yaml` in a pull request to see the plan; merge to apply.

## Setting up from a terminal instead

If you'd rather not use the bootstrap stack, create the same pieces with the CLI and
the AWS CLI (see
[CI Integration](https://www.synthetiq.com/docs/platform-docs/deployments/byoi/ci-integration)):

1. Two AWS roles trusting GitHub OIDC for this repo:
   - `synthetiq-infra-plan` — subject `repo:<owner>/<repo>:pull_request`, policy from `synthetiq infra permissions --stage generate`
   - `synthetiq-infra-apply` — subject `repo:<owner>/<repo>:ref:refs/heads/main`, policy from `synthetiq infra permissions --stage provision`

   Some GitHub organizations send *ID-qualified* subjects
   (`repo:<owner>@<org-id>/<repo>@<repo-id>:…`). IAM compares the subject exactly, so
   list both forms in the trust policy's condition.
2. The Synthetiq service account (role **CI Provision Apply**) and a trust for
   `repo:<owner>/<repo>:ref:refs/heads/main`, plus the ID-qualified form if your
   organization sends it:
   ```bash
   synthetiq service-account create <name> --role-id <role-id>
   synthetiq trust create --service-account-id <id> \
     --issuer https://token.actions.githubusercontent.com \
     --subject "repo:<owner>/<repo>:ref:refs/heads/main"
   ```
3. The config, the lockfile, and `_infra/github-ci.json`, committed on a branch:
   ```bash
   SYNTHETIQ_NPM_KEY=<your-key> npm install
   npx synthetiq infra init --domain apps.yourcompany.com
   echo '{ "aws_account_id": "111122223333", "organization_id": "<your-org-id>" }' > _infra/github-ci.json
   git add package-lock.json _infra && git commit -m "infra: initial config"
   ```

   With roles named differently, pass `plan-role-arn`, `apply-role-arn` and
   `organization-id` in `synthetiq-infra.yml` instead of writing `_infra/github-ci.json`.

## Nested layout

By default the infra root sits at the repo root. To keep it under a subdirectory
of a larger repo — e.g. a shared infrastructure monorepo:

```
your-repo/
└── partner/
    └── synthetiq/          ← the infra root
        ├── package.json
        ├── package-lock.json
        ├── .npmrc
        └── _infra/
            └── synthetiq.yaml
```

Move `package.json`, `package-lock.json`, `.npmrc`, and `_infra/` together into
that directory (they resolve as a unit), set `working-directory` in
`.github/workflows/synthetiq-configure.yml` to it, then make two edits in
`.github/workflows/synthetiq-infra.yml`:

1. **Set `working-directory`** in the `with:` block to that directory:
   ```yaml
   with:
     ...
     working-directory: partner/synthetiq
   ```
2. **Prefix the trigger `paths:`** with the same directory. GitHub Actions path
   filters are static globs — they can't read the input, so they must be edited
   by hand or CI won't run on your config changes:
   ```yaml
   pull_request:
     paths: ["partner/synthetiq/_infra/**", "partner/synthetiq/package.json", "partner/synthetiq/package-lock.json"]
   push:
     branches: [main]
     paths: ["partner/synthetiq/_infra/**", "partner/synthetiq/package.json", "partner/synthetiq/package-lock.json"]
   ```

Run the CLI (`npm install`, `synthetiq infra init`, etc.) from inside that
directory — it discovers `_infra/` by walking up, so any cwd at or below the
infra root works.

## Multiple regions

To provision more than one region in the same account, give each region its own
infra root under `<account-id>/<region>/`, and add a `strategy.matrix` over each
cell's `working-directory` so one workflow provisions them all. See
[Multiple regions](https://www.synthetiq.com/docs/platform-docs/deployments/byoi/multiple-regions).
