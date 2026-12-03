# ci-templates

Reusable GitLab CI YAML templates extending Auto DevOps with Rust build jobs and semantic-release automation.

![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/jukefr/ci-templates/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

## Included templates

- `Rust.gitlab-ci.yml` Rust test and build pipeline
- `Semantic-Release.gitlab-ci.yml` automatic dispatcher between npm and generic semantic-release configs
- `Semantic-Release-Base.gitlab-ci.yml` generic semantic-release template
- `Semantic-Release-NPM.gitlab-ci.yml` npm package semantic-release template

## Usage

Include the templates from your `.gitlab-ci.yml`:

```yaml
include:
  - template: Auto-DevOps.gitlab-ci.yml
  - project: '<namespace>/ci-templates'
    file:
      - '/Semantic-Release.gitlab-ci.yml'
      - '/Rust.gitlab-ci.yml'
```

## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).
