# terraform 0.11 aws 2.11

## import as one-to-many

```import.tf
provider "aws" {
  region                  = "ap-northeast-1"
  shared_credentials_file = "~/.aws/credentials"
  profile                 = "default"
  version                 = "2.11.0"
}

terraform {
  required_version = "0.11.0"
}

resource "aws_iam_user_group_membership" "naka-group-membership" {
  user = "naka"
  groups = [
    "developer",
  ]
}

resource "aws_iam_user_group_membership" "naka-group-membership" {
  user = "naka"
  groups = [
    "developer",
    "mcs",
  ]
}
```

```
terraform init
terraform import aws_iam_user_group_membership.naka-group-membership naka/developer/mcs
```

```terraform.tfstate
{
    "version": 3,
    "terraform_version": "0.11.0",
    "serial": 1,
    "lineage": "xxxxxxxxxxxxxxxxxxxxxxxxx",
    "modules": [
        {
            "path": [
                "root"
            ],
            "outputs": {},
            "resources": {
                "aws_iam_user_group_membership.naka-group-membership": {
                    "type": "aws_iam_user_group_membership",
                    "depends_on": [],
                    "primary": {
                        "id": "terraform-20200104151123442800000001",
                        "attributes": {
                            "groups.#": "2",
                            "groups.1111": "developer",
                            "groups.2222": "mcs",
                            "id": "terraform-20200104151123442800000001",
                            "user": "naka"
                        },
                        "meta": {},
                        "tainted": false
                    },
                    "deposed": [],
                    "provider": "provider.aws"
                }
            },
            "depends_on": []
        }
    ]
}
```

## import as one-to-one


```import.tf
provider "aws" {
  region                  = "ap-northeast-1"
  shared_credentials_file = "~/.aws/credentials"
  profile                 = "default"
  version                 = "2.11.0"
}

terraform {
  required_version = "0.11.0"
}

resource "aws_iam_user_group_membership" "naka-developer-membership" {
  user = "naka"
  groups = [
    "developer",
  ]
}

resource "aws_iam_user_group_membership" "naka-mcs-membership" {
  user = "naka"
  groups = [
    "mcs",
  ]
}
```

```
terraform init
terraform import aws_iam_user_group_membership.naka-developer-membership naka/developer
terraform import aws_iam_user_group_membership.naka-mcs-membership naka/mcs
```

```
{
    "version": 3,
    "terraform_version": "0.11.0",
    "serial": 2,
    "lineage": "xxxxxxxxxxxxxxxxxxx",
    "modules": [
        {
            "path": [
                "root"
            ],
            "outputs": {},
            "resources": {
                "aws_iam_user_group_membership.naka-developer-membership": {
                    "type": "aws_iam_user_group_membership",
                    "depends_on": [],
                    "primary": {
                        "id": "terraform-20200104151756859000000001",
                        "attributes": {
                            "groups.#": "1",
                            "groups.1111": "developer",
                            "id": "terraform-20200104151756859000000001",
                            "user": "naka"
                        },
                        "meta": {},
                        "tainted": false
                    },
                    "deposed": [],
                    "provider": "provider.aws"
                },
                "aws_iam_user_group_membership.naka-mcs-membership": {
                    "type": "aws_iam_user_group_membership",
                    "depends_on": [],
                    "primary": {
                        "id": "terraform-20200104151809495600000001",
                        "attributes": {
                            "groups.#": "1",
                            "groups.2222": "mcs",
                            "id": "terraform-20200104151809495600000001",
                            "user": "naka"
                        },
                        "meta": {},
                        "tainted": false
                    },
                    "deposed": [],
                    "provider": "provider.aws"
                }
            },
            "depends_on": []
        }
    ]
}
```

# terraform 0.12.18 aws 2.41

```
provider "aws" {
  region                  = "ap-northeast-1"
  shared_credentials_file = "~/.aws/credentials"
  profile                 = "default"
  version                 = "2.41.0"
}

terraform {
  required_version = "0.12.18"
}

resource "aws_iam_user_group_membership" "naka-developer-membership" {
  user = "naka"
  groups = [
    "developer",
  ]
}

resource "aws_iam_user_group_membership" "naka-mcs-membership" {
  user = "naka"
  groups = [
    "mcs",
  ]
}
```

```
{
  "version": 4,
  "terraform_version": "0.12.18",
  "serial": 2,
  "lineage": "xxx",
  "outputs": {},
  "resources": [
    {
      "mode": "managed",
      "type": "aws_iam_user_group_membership",
      "name": "naka-developer-membership",
      "provider": "provider.aws",
      "instances": [
        {
          "schema_version": 0,
          "attributes": {
            "groups": [
              "developer"
            ],
            "id": "terraform-20200104165852040700000001",
            "user": "naka"
          },
          "private": "xxxxx"
        }
      ]
    },
    {
      "mode": "managed",
      "type": "aws_iam_user_group_membership",
      "name": "naka-mcs-membership",
      "provider": "provider.aws",
      "instances": [
        {
          "schema_version": 0,
          "attributes": {
            "groups": [
              "mcs"
            ],
            "id": "terraform-20200104165839590000000001",
            "user": "naka"
          },
          "private": "xxxx"
        }
      ]
    }
  ]
}
```

