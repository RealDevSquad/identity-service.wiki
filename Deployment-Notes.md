# How Currently Identity Service Deployed?
Currently, we have a single AWS user on which we have deployed a production identity service that is using the main branch.

# How do we have to deploy it?
- [ ] We want to deploy the production and development on different AWS accounts from the main and develop branches respectively. For that, we have to follow the [Pipline Setup](https://github.com/Real-Dev-Squad/identity-service/issues/62) steps in both the accounts and get the credentials we want. and put it in the GitHub secrets.

- [ ] Delete the unnecessary roles and users.