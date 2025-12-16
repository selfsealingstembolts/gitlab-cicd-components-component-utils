### Component Utilities

This repository contains reusable components that provide useful utilities for managing GitLab CICD components.

### Usage

``` yaml
include:
  - component: $CI_SERVER_FQDN/components/component-utils/<name>@<VERSION>
```
where <name> is the template name and <VERSION> is the latest released tag or `main`.

### Inputs and Configuration
| Input                  | Default                                                    | Type            | Description                                                            |
|------------------------|------------------------------------------------------------|-----------------|------------------------------------------------------------------------|
