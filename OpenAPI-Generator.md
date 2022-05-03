# How to

***

## Setup

Install node.js 

`npm install @openapitools/openapi-generator-cli -g`\
`npm install @openapitools/openapi-generator-cli -D`

## Generate Code
`npx @openapitools/openapi-generator-cli generate -i http://localhost:8080/musicshop-1.0/api/openapi.json -g <yourLanguage> -o <destPath>`

Available Languages (Client generators): [GeneratorList](https://openapi-generator.tech/docs/generators)