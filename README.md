# GroundWerk.InnerSource

GroundWerk.InnerSource holds the company-wide NuGet packages, the shared code that every team's services use the same way: the OpenTelemetry setup first, and later the auth package and the fake token issuer for tests (CODE-11). Any team can change a package through a PR, and each release goes to nuget.org, so a service takes a change only by moving to a new version of the package, never through a project reference (CODE-3).

## Packages

- `GroundWerk.Telemetry`: one call, `builder.AddTelemetry()`, sets up OpenTelemetry traces, metrics and structured logs for ASP.NET Core and HttpClient (OBS-1), and names the service after the application unless `OTEL_SERVICE_NAME` names it. When configuration sets `OTEL_EXPORTER_OTLP_ENDPOINT`, all three go there over OTLP, with the headers and protocol from the other standard `OTEL_` settings, which an Aspire AppHost sets for each project it starts. Requests to `/health` aren't traced, since probes call it every few seconds.

## Using a package

Each release is on nuget.org, so add a package as you would any other, such as `dotnet add package GroundWerk.Telemetry`, with no sign-in.

To try a change before it's released, build it yourself, since no build pushes prereleases. In GroundWerk's dev container, `dotnet run build.cs` in this repo writes the packages to artifacts/packages. Then add that folder as a local source to the consuming repo's nuget.config, with `GroundWerk.*` mapped to it, for that restore only, and take it out again before you commit.

## Versions and releases

Versions come from git tags through MinVer and follow semantic versioning: a new major version for a change that can break a caller, such as a removed or renamed public member, a minor version for a new feature, and a patch for a fix.

- Only a version tag's build pushes to the feed. PR builds and builds of main build and test the packages but push nothing.
- To release, tag the PR's merge commit on main with the next version and push the tag, such as `git tag -a v1.1.0 -m "v1.1.0: what changed"` and `git push origin v1.1.0`. The tag's build pushes that version to the feed only if the tag is on main, so a tag on any other commit, such as your branch's last commit, fails its build and pushes nothing. Pipeline mirror-to-github in the GroundWerk repo then copies the tag to this repo's copy on GitHub, every day at 06:00 UTC or when someone runs it, and workflow publish-to-nuget-org there publishes that version to nuget.org, again only if the tag is on main.
- A version can't be replaced once it's in the feed or on nuget.org, where an owner can unlist a version but not delete it, so never move or delete a tag, and fix a bad release with the next patch.
- Once a version is on nuget.org, Renovate opens a PR in each repo that uses the package to move it there. To make every repo move past a version, such as one with a security flaw, add the package, the version to reach and a deadline to GroundWerk's infra/azdo/minimum-versions.tf through a PR. A build that uses an older version then warns until the deadline and fails from that day on, in UTC.

## Building

`dotnet run build.cs` builds and tests the solution, then packs each project under src into artifacts/packages. Name targets to run fewer, such as `dotnet run build.cs -- test`. Pipeline build-innersource runs it on each change to main, on each version tag and as main's PR build.

## Part of GroundWerk

GroundWerk.InnerSource is one of GroundWerk's three repos, with GroundWerk and GroundWerk.PipelineTemplates, and GroundWerk's README says what the kit is and how to start. The repos live in Azure DevOps, and this copy on GitHub is a read-only mirror of main and the tags (docs/adr/0013 in the GroundWerk repo), so a pull request opened on GitHub isn't merged.

## License

MIT, as LICENSE says.
