# meta-git

`meta-git` helps platform teams navigate and manage working directories for
large, poly-repository organizations with hundreds or thousands of GitHub
repositories.

> **Status:** Early development. The core GitHub workflow is available, but the
> configuration format and command behavior may still change.

## How it works

`meta-git` creates a local directory tree that mirrors one or more GitHub
namespaces. A namespace may belong to a GitHub organization or a personal user
account. Fetching a namespace creates a lightweight placeholder for each
repository rather than cloning every repository immediately. Opening or
explicitly cloning a repository replaces its placeholder with a normal Git
checkout.

This provides a discoverable view of all repositories without the disk usage
and network cost of cloning them all.

## Usage

### Initialize a workspace

Run `init` in the directory that should contain the organization folders:

```console
$ mkdir company-source
$ cd company-source
$ meta-git init --github
```

The `--github` flag selects GitHub as the repository provider. This explicit
provider selection leaves room for other source-control systems in the future;
GitHub is the only planned provider today. Without a custom server, it connects
to `github.com`.

GitHub access uses the [GitHub CLI](https://cli.github.com/) (`gh`). It must be
installed and authenticated for the selected server before initialization:

```console
$ gh auth login --hostname github.com
$ meta-git init --github
```

For GitHub Enterprise, provide the server hostname:

```console
$ meta-git init --github --server github.example.com
```

Initialization stores the selected provider and server in the workspace.
Organizations are added separately so the workspace can be expanded later
without being initialized again.

Workspace settings are stored in `.meta-git.json` at the workspace root.

### Add organizations

Add one organization by name:

```console
$ meta-git org add platform
```

Run the command again to add another organization:

```console
$ meta-git org add developer-tools
```

Add every organization available to the authenticated user on the configured
GitHub server or enterprise:

```console
$ meta-git org add --all
```

The `--all` flag applies only to organization discovery; repositories are still
represented by lightweight placeholders until cloned on demand. Organization
commands use the provider and server saved by `meta-git init`.

Adding one organization records its name locally and does not require GitHub
organization-administration permissions. Access to its repositories is checked
when `meta-git fetch` runs. A personal GitHub username can also be added with the
same command; `fetch` detects whether each configured name is an organization or
user account. Adding a name also creates its namespace directory in the
workspace and immediately fetches its repository placeholders. The completion
message lists only the organizations and repositories added by that command.

### Fetch repository metadata

Fetch all configured organizations from the workspace root:

```console
$ meta-git fetch
```

Fetch only the organization represented by the current directory:

```console
$ cd platform
$ meta-git fetch
```

Fetching synchronizes the local repository listing with GitHub. For each
repository that has not been cloned, `meta-git` creates an executable
placeholder that delegates to:

```console
meta-git clone platform/example-service
```

Repositories already cloned locally are left intact. If a repository is deleted
or archived on GitHub, its un-cloned placeholder is removed on the next fetch;
an existing local checkout is left intact.
The completion message counts only placeholders created by that fetch; existing
placeholders and checkouts are not included. Newly created repositories are also
listed by their `organization/repository` name.

### Clone a repository on demand

Clone by its `organization/repository` name:

```console
$ meta-git clone platform/example-service
```

The command replaces the matching placeholder with a Git checkout at the same
path:

```text
company-source/
└── platform/
    ├── example-service/     # cloned Git working tree
    └── another-service      # lightweight placeholder
```

Executing a repository placeholder performs the same on-demand clone, allowing
users to browse the organization directory and materialize only the repositories
they need. `meta-git` asks `gh` for the repository's SSH clone URL and performs
the checkout with the standard `git clone` command, so Git must also be installed
and SSH access must be configured for the selected GitHub server. Clone progress,
errors, and interactive SSH prompts are passed directly through to the terminal.

## Global options

The CLI currently reserves these global options:

```text
-v, --verbose...  Increase output verbosity; repeat for more detail
-h, --help        Print help
-V, --version     Print version
```

Examples:

```console
$ meta-git --help
$ meta-git -v fetch
$ meta-git -vv clone platform/example-service
```

## Typical workflow

```console
$ mkdir company-source && cd company-source
$ meta-git init --github
$ meta-git org add platform
$ meta-git fetch
$ cd platform
$ ./example-service
$ cd example-service
$ git status
```

After the placeholder runs, `example-service` is an ordinary Git checkout and
can be used with standard Git tooling.
