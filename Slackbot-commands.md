Gennaker comes with a built-in Slack bot invokable using `/gennaker` in a channel.
Available commands:
* `list` : list available deployments
* `create $name $chart_name $chart_version $repository_url` : register a new deployment (application) in gennaker. All parameters are mandatory
* `status $deployment_name` : list the current latest release for each namespace
* `history $deployment_name $namespace` : list 5 most recent releases
* `notify $deployment_name $image_tag $release_values` : informs gennaker that a new version of the deployment is available. If an automatic release is configured, then use $release_values to customize installation.
* `promote $deployment_name $from_namespace $revision $release_values` : promotes specified revision from specified namespace to next namespaces in the pipeline. If no revision is specified, promotes the version associated with the latest release.
* `rollback $deployment_name $namespace $revision` : rollbacks $deployment_name within the $specified namespace. If no revision is specified, then the release before the last will be used, otherwise gennaker will restore the specified revision.