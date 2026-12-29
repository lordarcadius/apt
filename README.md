# apt

The files that `apt` reads at `https://downloads.vipuljha.com/apt/<project>/`. Each project has its own folder, signed with its own key.

Do not edit a project's folder by hand. Its release pipeline replaces the whole folder with each new version.

## Add a project

1. Make a key pair, and add its public half to this repository as a deploy key with write access.
2. Put the private half into a secret of the project's repository.
3. Let the project's release pipeline push its signed files into the folder `<project>`. [Qlyro's pipeline](https://github.com/lordarcadius/qlyro/blob/main/.github/workflows/release.yml) is an example.

The pages for people are in [lordarcadius.github.io](https://github.com/lordarcadius/lordarcadius.github.io).
