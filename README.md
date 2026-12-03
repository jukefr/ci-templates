# [ci-templates](https://code.juke.fr/kay/ci-templates)
gitlab ci templates to extend autodevops

![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/jukefr/ci-templates/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

## usage

```yaml
include:
  - template: Auto-DevOps.gitlab-ci.yml    # default autodevops gitlab templates
  - project: 'kay/ci-templates'            # custom templates
    file:
      - '/Semantic-Release.gitlab-ci.yml'  # will automatically distinguish between npm and non-npm repo
      - '/Rust.gitlab-ci.yml'
      ...
```


## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).

## Development

To clone the repository locally:

```bash
$ git clone https://code.juke.fr/kay/ci-templates.git
```

## Contributing

More to come later.

### Issues
Open new issues by mailing [eutychia.gitlab+ci-templates-issue@gmail.com](mailto:eutychia.gitlab+ci-templates-issue@gmail.com)

---
beep boop

