# TemplateFox Java SDK

Official Java SDK for [TemplateFox](https://templatefox.com) - Generate PDFs from HTML templates via API.

[![Maven Central](https://img.shields.io/maven-central/v/io.github.templatefoxpdf/sdk)](https://central.sonatype.com/artifact/io.github.templatefoxpdf/sdk)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Installation

### Maven

```xml
<dependency>
    <groupId>io.github.templatefoxpdf</groupId>
    <artifactId>sdk</artifactId>
    <version>1.13.0</version>
</dependency>
```

### Gradle

```groovy
implementation 'io.github.templatefoxpdf:sdk:1.13.0'
```

## Quick Start

Get your API key from the [dashboard](https://app.templatefox.com/dashboard/api).

```java
import com.templatefox.sdk.ApiClient;
import com.templatefox.sdk.api.PdfApi;
import com.templatefox.sdk.model.CreatePdfRequest;

public class Example {
    public static void main(String[] args) {
        // Initialize the client
        ApiClient client = new ApiClient();
        client.setRequestInterceptor(builder ->
            builder.header("x-api-key", "your-api-key"));

        PdfApi api = new PdfApi(client);

        // Generate a PDF
        CreatePdfRequest request = new CreatePdfRequest()
            .templateId("YOUR_TEMPLATE_ID")
            .putDataItem("name", "John Doe")
            .putDataItem("invoice_number", "INV-001")
            .putDataItem("total_amount", 150.00);

        try {
            var response = api.createPdf(request);
            System.out.println("PDF URL: " + response.getUrl());
            System.out.println("Credits remaining: " + response.getCreditsRemaining());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

## Features

- **Template-based PDF generation** - Create templates with dynamic variables, generate PDFs with your data
- **Signed download URLs** - Each PDF comes back as a signed URL with a configurable expiration
- **S3 integration** - Upload generated PDFs directly to your own S3-compatible storage
- **Java 11+** - Built on the JDK `java.net.http` client

## API Methods

### PDF Generation

```java
CreatePdfRequest request = new CreatePdfRequest()
    .templateId("TEMPLATE_ID")
    .putDataItem("name", "John Doe")
    .expiration(86400)               // URL expiration in seconds
    .filename("invoice-001");        // Custom filename

var response = api.createPdf(request);
```

The response carries a signed URL: download the file from it. The SDK cannot parse the `binary` export type;
if you need the PDF bytes in the response itself, call the REST API directly with `export_type: "binary"`.

### Templates

```java
import com.templatefox.sdk.api.TemplatesApi;

TemplatesApi templatesApi = new TemplatesApi(client);

// List all templates (pass "pdf" or "image" to filter by kind)
var templates = templatesApi.listTemplates(null);
for (var template : templates.getTemplates()) {
    System.out.println(template.getId() + ": " + template.getName());
}

// Get template fields
var fields = templatesApi.getTemplateFields("TEMPLATE_ID");
for (var field : fields) {
    System.out.println(field.getKey() + ": " + field.getType());
}
```

### Account

```java
import com.templatefox.sdk.api.AccountApi;

AccountApi accountApi = new AccountApi(client);

// Get account info
var account = accountApi.getAccount();
System.out.println("Credits: " + account.getCredits());
System.out.println("Email: " + account.getEmail());

// List transactions
var transactions = accountApi.listTransactions(100, 0);
for (var tx : transactions.getTransactions()) {
    System.out.println(tx.getTransactionType() + ": " + tx.getCredits());
}
```

### S3 Integration

```java
import com.templatefox.sdk.api.IntegrationsApi;
import com.templatefox.sdk.model.S3ConfigRequest;

IntegrationsApi integrationsApi = new IntegrationsApi(client);

// Save S3 configuration
S3ConfigRequest s3Config = new S3ConfigRequest()
    .endpointUrl("https://s3.amazonaws.com")
    .accessKeyId("AKIAIOSFODNN7EXAMPLE")
    .secretAccessKey("your-secret-access-key")
    .bucketName("my-pdf-bucket")
    .defaultPrefix("generated/pdfs/");

integrationsApi.saveS3Config(s3Config);

// Test connection
var test = integrationsApi.testS3Connection();
System.out.println("Connection: " + (test.getSuccess() ? "OK" : "Failed"));
```

## Configuration

```java
ApiClient client = new ApiClient();
client.setBasePath("https://api.templatefox.com");  // Default API URL
client.setRequestInterceptor(builder ->
    builder.header("x-api-key", System.getenv("TEMPLATEFOX_API_KEY")));

// Configure the client before creating the API classes: they copy its settings
PdfApi api = new PdfApi(client);
```

## Error Handling

```java
import com.templatefox.sdk.ApiException;

try {
    var response = api.createPdf(request);
} catch (ApiException e) {
    switch (e.getCode()) {
        case 401:
            System.err.println("Invalid API key");
            break;
        case 402:
            System.err.println("Insufficient credits");
            break;
        case 403:
            System.err.println("Template not found or not accessible with this API key");
            break;
        default:
            System.err.println("Error: " + e.getMessage());
    }
}
```

## Documentation

- [API Documentation](https://templatefox.com/docs)
- [Swagger UI](https://api.templatefox.com/docs)
- [Get your API key](https://app.templatefox.com/dashboard/api)

## Support

- Email: support@templatefox.com
- Issues: [GitHub Issues](https://github.com/TemplateFoxPDF/javasdk/issues)

## License

MIT License - see [LICENSE](LICENSE) for details.
