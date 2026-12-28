# CloudOpsHub CI-only Security Integration

The repository's existing `.github/workflows/ci-cd.yml` builds and pushes to GHCR. **Disable/remove that existing workflow** if CI-only operation is desired. The new `.github/workflows/ci-security.yml` never publishes or deploys artifacts.

1. Add `.github/workflows/ci-security.yml` and `sonar-project.properties` at repository root.
2. GitHub repository Settings -> Secrets and variables -> Actions:
   - Secret `SONAR_TOKEN`: SonarQube token authorized to analyze the project.
   - Variable `SONAR_HOST_URL`: HTTP(S) URL reachable from the CI runner.
3. The local Windows `http://localhost:9000` SonarQube is not accessible from GitHub-hosted runners. Host SonarQube at a reachable secured URL or use a self-hosted runner with access to the instance; change `runs-on` for the `sonarqube` job as needed.
4. Ensure SonarQube project key matches `sonar.projectKey`; assign a Quality Gate. Pull request analysis capabilities depend on edition.
5. Run workflow via Actions or push code to main. Review individual job statuses.

`sonar.qualitygate.wait=true` makes the scan step fail on a failed gate. Trivy's `exit-code: '1'` blocks HIGH and CRITICAL findings (by default `ignore-unfixed: true` excludes unpatched findings from blocking).

`test` creates `coverage.xml` and uploads it for the SonarQube job. A standalone Docker image is built and scanned but not pushed.

Versions of third-party GitHub Actions should be pinned to full SHAs when hardening the pipeline.
