# Hidden Parameter Plugin

[![Jenkins Plugin](https://img.shields.io/jenkins/plugin/v/hidden-parameter.svg)](https://plugins.jenkins.io/hidden-parameter)
[![GitHub release](https://img.shields.io/github/release/jenkinsci/hidden-parameter-plugin.svg?label=changelog)](https://github.com/jenkinsci/hidden-parameter-plugin/releases/latest)
[![GitHub license](https://img.shields.io/github/license/jenkinsci/hidden-parameter-plugin)](https://github.com/jenkinsci/hidden-parameter-plugin/blob/main/LICENSE)
[![Jenkins Plugin Installs](https://img.shields.io/jenkins/plugin/i/hidden-parameter.svg?color=blue)](https://plugins.jenkins.io/hidden-parameter)

Provide `hidden` parameter to Jenkins Jobs. Similar to `string` parameter but not displayed on the UI when triggering the jobs. 

Useful when administrators want to provide a default value for some parameters/variables of jobs without showing them on the build form.

## Limitations

A hidden parameter is a string parameter that is only hidden from the *Build with Parameters* form. It is neither enforced nor secret:

* **The value can be overridden.** Users with the *Job/Build* permission can set any value when they trigger a build, for example with `buildWithParameters?MY_PARAM=other` or the remote access API. The default value is only used when no value is supplied. Do not rely on a hidden parameter to restrict what a build can do. To force a value, set it in the job configuration or the `Jenkinsfile` instead of using a parameter.
* **The value is not secret.** Like any string parameter, the default value and the value of each build can be read by users with the *Job/Read* permission, for example from the remote access API (`/api/json`), the build *Parameters* page, or the page source of the build form. Do not store passwords, tokens or other sensitive data in a hidden parameter. Use the [Credentials plugin](https://plugins.jenkins.io/credentials/) or a password parameter instead.

## Examples

In freestyle jobs

![](images/JobConfiguration1.png)

Parameter is not visible on the UI

![](images/JobConfiguration2.png)

Parameter is set for the job

![](images/JobConfiguration3.png)

## Pipeline support

```
parameters {
    hidden(name: 'hidden_param', defaultValue: 'hidden_value', description: 'Hidden parameter')
}
```

## JobDSL support

```
parameters {
    hidden {
        name('param_hidden')
        defaultValue('hidden_value')
        description('Hidden parameter')
    }
}
```
