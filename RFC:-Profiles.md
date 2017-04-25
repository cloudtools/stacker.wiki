The AWS SDK's (and AWS CLI) support configuration of various "profiles" via the default ~/.aws/config and ~/.aws/credentials files. Profiles would be a natural way to support cross region and cross account provisioning of stacks.

As an example, say you wanted to provision a set of stacks in both us-east-1 and us-west-1 for redundancy. With profile support, you could do something like this:


```console
$ echo <<EOF > aws_config
[profile prod@us-east-1]
region = us-east-1
role_arn = arn:aws:iam::1234:role/Stacker

[profile prod@us-west-1]
region = us-east-1
role_arn = arn:aws:iam::1234:role/Stacker
EOF
```

Then specify the profile to build a stack with:

```yaml
stacks:
  - name: vpc-east
    profile: prod@us-east-1
  - name: vpc-west
    profile: prod@us-west-1
```

Then build out the stacks using the given profiles:

```console
$ AWS_CONFIG_FILE=aws_config stacker build
```

## Implementation

There's a few areas within Stacker that should be refactored to make this easy:

1. **Remove the --region flag or replace it with a --default-profile flag**: The --region flag won't make a lot of sense in a profile world, but it might make sense to have a --default-profile flag, which would be used to specify the default profile when one isn't explicitly provided for a stack (and also as the profile to use for uploading to s3).
2. **Refactor lookups/providers to support profiles**