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

```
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