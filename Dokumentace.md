Pro dokumentaci endpoitu jeb dobre pouzivat openApi definici. Jedna se o standart, jak popisovat API. Jenda se o json/qaml soubor.
Tento soubor pak lze importovat do posmana...
pro zobrazeni lze vyuzit swagger `docker run -p 80:8080 -v ./openApi.yaml:/app/swagger.json swaggerapi/swagger-ui` [doc](https://swagger.io/docs/open-source-tools/swagger-ui/usage/installation/)

Swagger lze exportovat z konzole [doc](https://github.com/domaindrivendev/Swashbuckle.AspNetCore#swashbuckleaspnetcorecli)
```
dotnet tool install --version 6.4.0 Swashbuckle.AspNetCore.Cli
swagger tofile --output ~/dev/openapi.yaml bin/Debug/net6.0/Unknown.Api.dll v1
```