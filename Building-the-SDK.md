A pre-generated version of the latest SDK is included in the `sdk` folder. This is based on the [OpenAPI specification](https://github.com/OAI/OpenAPI-Specification) specification named `lusid.json `in the root folder. The most up to date version of the OpenAPI specification can be downloaded from https://api.lusid.com/swagger/v0/swagger.json

# Generating the SDK

If you would prefer to generate the Python SDK locally from the FINBOURNE OpenAPI specification, follow these steps:
  1. download the latest swagger.json file from https://api.lusid.com/swagger/index.html
  1. save it in this directory as `lusid.json`
  1. run `docker-compose up --build && docker-compose rm -f`
