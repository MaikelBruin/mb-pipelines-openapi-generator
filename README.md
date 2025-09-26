# mb-pipelines-openapi-generator

Pipeline to generate clients and mocks based on openapi specification using the openapi generator.
For more information:
- https://github.com/OpenAPITools/openapi-generator/tree/master
- https://github.com/OpenAPITools/openapi-generator/blob/master/docs/generators/java.md

## local usage
First download the jar using the [openapi readme](https://github.com/OpenAPITools/openapi-generator/tree/master?tab=readme-ov-file#13---download-jar).
example commands:

### local debugging
```
java -jar openapi-generator-cli-7.15.0.jar generate -i openapi.yaml --template-dir supporting-files/generator-templates/java/jersey3  -c supporting-files/generator-configs/java-jersey3.yaml -o ./generated-client
```

Output json model for operations to use in template files
```
java -jar openapi-generator-cli-7.15.0.jar generate -i openapi.yaml --template-dir supporting-files/generator-templates/java/jersey3  -c supporting-files/generator-configs/java-jersey3.yaml -o ./generated-client --global-property debugOperations=true 
```

### mock
```
java -jar openapi-generator-cli-7.15.0.jar generate -i supporting-files/oas-input/petstore-api.yaml -g java-wiremock -o ./target/generated-mock/petstore --api-name-suffix api --invoker-package mb.demos.openapi.generated.mock.petstore.client --api-package mb.demos.openapi.generated.mock.petstore.api --model-package mb.demos.openapi.generated.mock.petstore.model --additional-properties=groupId=mb.demos.openapi.generated.mock,artifactId=petstore-mock,artifactVersion=1.0.0-SNAPSHOT,dateLibrary=java8,useJakartaEe=true,openApiNullable=false,serializableModel=true,serializationLibrary=jackson,legacyDiscriminatorBehavior=true
```