This patten covers the following phrase in the Terraform Registry:

`(Required) A <name of block> block as defined below.`

Example:

`(Required) A time_period block as defined below.`

# Simple use case

In the `configuration.tfvars` file:

```terraform
time_period = {
  start_date = "2022-06-01T00:00:00Z"
}
```

In the resource file:

```terraform
time_period {
  start_date = try(var.settings.time_period.start_date, join("", [formatdate("YYYY-MM", timestamp()), "-01T00:00:00Z"]))
  end_date   = try(var.settings.time_period.end_date, null)
}
```

- No `for_each` required since there is only one block