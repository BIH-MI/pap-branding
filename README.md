<p align="center">
  <img src="images/logo.png" width="200" alt="PAP logo">
</p>

# PAP – Project Application Portal | Branding

Sample branding package for [PAP](https://github.com/BIH-MI/pap). It replaces the texts of PAP (UI labels, e-mail
templates, enum names and validation messages) at build time, without changes to the PAP code.

This repository contains the **neutral texts of PAP** as a starting point. Copy it, change the texts for your
organisation and publish the package to your own NuGet feed.

## Contents

| Path | Purpose |
|---|---|
| `contentFiles/*.resx` | The resource files that replace those in `PAPResources/` of PAP: `Resource`, `EmailResource`, `EnumResource`, `ValidationErrorMessageResource`, each in German (default) and English (`.en`) |
| `buildTransitive/pap-branding.targets` | MSBuild targets that remove the built-in resource files of `PAPResources` and embed the ones of this package instead |
| `nuget-marker/_._` | Empty marker file, packed as `lib/net8.0/_._` and `ref/net8.0/_._` so that NuGet accepts a package without assembly |
| `pap-branding.csproj` | Packs the files above as NuGet package `pap-branding` |
| `.github/workflows/pack.yml` | Packs the package on every push and publishes it to GitHub Packages for a version tag |

## How it works

PAP references the package only when branding is enabled (`PAPResources/PAPResources.csproj`):

```xml
<ItemGroup Condition="'$(PrivateBranding)'=='true'">
  <PackageReference Include="pap-branding" Version="1.1.12" />
</ItemGroup>
```

During the build of `PAPResources`, the targets of this package

1. find all `.resx` files of the package,
2. remove the resource files of the same name from `PAPResources`,
3. embed the files of the package under the same resource names (`PAP.Resources.Resource`, `PAP.Resources.Resource.en`, ...).

The texts are compiled into the application. To change them, build PAP again; a running container cannot be
rebranded.

## Versions

The package version in this repository is a **sample version, `1.0.0`**. PAP itself references the version of the
branding package it was built with (see the `PackageReference` above, e.g. `1.1.12`). The two must match, so for your
own branding:

1. choose your version and set it in `pap-branding.csproj` (`<Version>`) or as git tag (see [Publish](#publish));
2. set **the same version** in the `PackageReference` of `PAPResources/PAPResources.csproj` in your PAP checkout or
   build.

Use your own version numbers rather than the ones of other organisations, and raise the version with every change of
the texts, because NuGet caches a package version once it is restored.

## Create your own branding

1. **Copy** this repository.
2. **Change the texts** in `contentFiles/*.resx`, e.g. with the resource editor of Visual Studio. Change only the
   values, never the keys (`<data name="...">`), and keep every key: a missing key shows the key name in PAP.
3. **Set the version** as described under [Versions](#versions).
4. **Pack** the package:

   ```bash
   dotnet pack pap-branding.csproj -c Release -o out
   ```

5. **Publish** `out/pap-branding.<version>.nupkg` to your NuGet feed (see below).

## Publish

### GitHub Packages (workflow in this repository)

GitHub has a NuGet registry (GitHub Packages) per user or organisation:
`https://nuget.pkg.github.com/<OWNER>/index.json`. The workflow `.github/workflows/pack.yml`

- packs the package on every push and pull request and keeps it as build artifact for 7 days
  (version `<csproj version>-ci.<run number>`),
- publishes it to the GitHub Packages registry of the repository owner when a tag `v<version>` is pushed, with the
  version of the tag:

  ```bash
  git tag v1.0.0
  git push origin v1.0.0
  ```

The workflow uses the `GITHUB_TOKEN` of the run; the repository needs no secret. Reading from GitHub Packages always
requires authentication, also for public packages: use a personal access token (classic) with the scope
`read:packages`.

### Other registries

Any NuGet feed works, e.g. GitLab Package Registry or Azure Artifacts:

```bash
dotnet nuget push out/pap-branding.<version>.nupkg --source <feed-url> --api-key <token>
```

## Build PAP with your branding

Register your feed and build PAP with `PrivateBranding=true`.

**Locally:**

```bash
dotnet nuget add source <feed-url> --name pap-branding --username <user> --password <token>
dotnet build PAP.sln -p:PrivateBranding=true
```

For GitHub Packages, `<feed-url>` is `https://nuget.pkg.github.com/<OWNER>/index.json`, `<user>` your GitHub user and
`<token>` a token with `read:packages`.

The build log shows `[BrandingPkg] Overlay active` and the files that were used.

**Docker:** pass the feed and the flag as build arguments, the token as build secret (see `PAPWeb/Dockerfile` and
`INSTALLATION.md` of PAP; the arguments are named after GitLab but take any NuGet feed):

```bash
docker build -f PAPWeb/Dockerfile \
  --build-arg PRIVATE_BRANDING=true \
  --build-arg GITLAB_NUGET_URL=<feed-url> \
  --build-arg GITLAB_USER=<user> \
  --secret id=gitlab_token,src=<file with the token> \
  .
```

Without `PrivateBranding=true`, PAP uses its built-in neutral texts.

## Keeping up with PAP

New PAP versions can add resource keys. When you update PAP:

1. compare the keys of `PAPResources/*.resx` in PAP with those of your package,
2. add the new keys with your texts,
3. raise the package version and the reference in `PAPResources/PAPResources.csproj`.

This repository is updated with the neutral texts of PAP for this purpose.

## License

Apache License 2.0, see [LICENSE](LICENSE).
