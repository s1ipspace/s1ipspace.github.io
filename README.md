# Sieun Lee

Personal homepage of Sieun Lee, an undergraduate student in Mechanical Engineering and Computer Science & Engineering at Sungkyunkwan University.

Website: https://s1ipspace.github.io

## Editing

| Content | File |
| --- | --- |
| Introduction, education, projects, experience, skills, contact | `index.md` |
| Profile, email, GitHub account, site settings | `_config.yml` |
| Navigation | `_data/navigation.yml` |
| Colors, typography, spacing | `assets/css/main.scss` |
| Profile photo | `assets/images/profile.jpg` |

## Local development

Requires Ruby 3.3 and Bundler.

```sh
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000. Restart the server after changing `_config.yml`.

## Deployment

GitHub Actions builds and deploys the site when changes are pushed to `main`. In **Settings → Pages**, set the publishing source to **GitHub Actions**.

## Theme

Built with [Jekyll](https://jekyllrb.com/) and [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) by Michael Rose, version 4.28.1. The theme is used under the MIT license; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
