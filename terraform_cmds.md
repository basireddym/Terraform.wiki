$ terraform state list

aws_instance.example
aws_s3_bucket.b

$ terraform state rm aws_instance.example

Removed aws_instance.example
Successfully removed 1 resource instance(s).

$ terraform state list

aws_s3_bucket.b

$ terraform destroy

aws_s3_bucket.b: Refreshing state... [id=raaeddy789]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  - destroy

Terraform will perform the following actions:

`  # aws_s3_bucket.b will be destroyed`

$ terraform import aws_instance.example i-08e5aea2e5cc1e621

aws_instance.example: Importing from ID "i-08e5aea2e5cc1e621"...
aws_instance.example: Import prepared!
  Prepared aws_instance for import
aws_instance.example: Refreshing state... [id=i-08e5aea2e5cc1e621]

Import successful!

The resources that were imported are shown above. These resources are now in
your Terraform state and will henceforth be managed by Terraform.


$ terraform state list

aws_instance.example