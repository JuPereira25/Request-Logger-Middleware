# HTTP Logging Middleware no ASP.NET Core

Esse lab foi feito para criar um middleware nativo do ASP.NET Core para capturar informações específicas de uma requisição.

No `Program.cs`, adicionei essa linha:

```csharp
// o AddHttpLogging chama o servico do http log
builder.Services.AddHttpLogging(o =>
// o "o" é uma var da expressão lambda que representa o obj de config, pode ser nomeado.
// LoggingFields é a propriedade que define quais informações posso capturar no log
{
    o.LoggingFields = HttpLoggingFields.RequestMethod
        | HttpLoggingFields.RequestPath
        | HttpLoggingFields.ResponseStatusCode
        | HttpLoggingFields.Duration;

    o.CombineLogs = true; // agrupa as informações de entrada/saida em uma unica linha no log.
});
```

No `appsettings.Development.json`, adicionei essa linha dentro de `LogLevel`:

```json
"Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware": "Information"
```
Ela serve para liberar a exibição dos logs da requisição no console, já que o padrão `"Microsoft.AspNetCore": "Warning"` bloqueia mensagens de nível `Information`.

## Resultado

![Log da requisição](./info.JPG)

