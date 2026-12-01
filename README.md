# magento2-ReachDigital_ApolloSandbox

Deprecated, use https://github.com/graphcommerce-org/magento2-GraphCommerce_GraphiQL, which embeds under adminhtml

Embeds [Apollo Sandbox](https://www.apollographql.com/docs/graphos/explorer/sandbox) at `{{base_url}}/graphql-sandbox` for easier debugging of Magento GraphQL
calls using the xdebug cookie helper extension.

Installation:
```
composer require reach-digital/magento2-apollo-sandbox
bin/magento setup:upgrade
```
