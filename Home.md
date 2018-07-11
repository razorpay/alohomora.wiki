# Usage Instructions

Make sure you have a template file, for eg (`config.ini.j2`)

```
# {{ alohomora_managed }}
DB_PASSWORD      = {{ lookup('db_password') }}
```

And the secret committed via credstash:

`credstash -r ap-south-1 -t credstash-prod-racing put db_password @db_password.txt`

Then, you can run the following during your deployments:

```bash
alohomora cast --env prod --app racing config.ini.j2
```

Then a file called `config.ini` will be generated:

`DB_PASSWORD      = password`

which can be picked up by your application.