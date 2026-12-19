# mb-pipelines-openapi-generator

Pipeline to generate clients and mocks based on openapi specification using the openapi generator.
For more information:
- https://github.com/OpenAPITools/openapi-generator/tree/master
- https://github.com/OpenAPITools/openapi-generator/blob/master/docs/generators/java.md

## local usage
First download the jar using the [openapi readme](https://github.com/OpenAPITools/openapi-generator/tree/master?tab=readme-ov-file#13---download-jar).

Run all commands **from the repository root**: the generator config sets `templateDir`
as a relative path, so it is resolved against the working directory.

example commands:

### local debugging
```
java -jar openapi-generator-cli-7.15.0.jar generate -i supporting-files/oas-input/petstore-api.yaml -c supporting-files/generator-configs/java-jersey3.yaml -o ./target/generated-client
```

Use `java-jersey3-no-template.yaml` instead to generate with the stock jersey3
templates (no interface/Client split, no mock providers).

Output json model for operations to use in template files
```
java -jar openapi-generator-cli-7.15.0.jar generate -i supporting-files/oas-input/petstore-api.yaml -c supporting-files/generator-configs/java-jersey3.yaml -o ./target/generated-client --global-property debugOperations=true
```

### via docker (as the pipeline does it)
`-w /local` is required so that the relative `templateDir` in the config resolves
inside the mount; the image itself has no working directory set, so it defaults to `/`.
```
docker run --rm -v "$PWD:/local" -w /local openapitools/openapi-generator-cli:v7.15.0 generate -i /local/supporting-files/oas-input/petstore-api.yaml -c /local/supporting-files/generator-configs/java-jersey3.yaml -o /local/target/generated-client
```

### mock
Generate a WireMock-based mock server from a spec with the stock `java-wiremock` generator:
```
java -jar openapi-generator-cli-7.15.0.jar generate -i supporting-files/oas-input/petstore-api.yaml -g java-wiremock -o ./target/generated-mock/petstore --api-name-suffix api --invoker-package mb.demos.openapi.generated.mock.petstore.client --api-package mb.demos.openapi.generated.mock.petstore.api --model-package mb.demos.openapi.generated.mock.petstore.model --additional-properties=groupId=mb.demos.openapi.generated.mock,artifactId=petstore-mock,artifactVersion=1.0.0-SNAPSHOT,dateLibrary=java8,useJakartaEe=true,openApiNullable=false,serializableModel=true,serializationLibrary=jackson,legacyDiscriminatorBehavior=true
```
