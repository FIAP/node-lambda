# Diagrama de Sequência - Lambda Stock Data Downloader

## 📊 Visualização

O arquivo `sequence-diagram.mmd` contém o diagrama Mermaid completo do fluxo de execução.

## 🔄 Fluxo Principal

1. **Cliente** faz requisição HTTP POST para LocalStack
2. **LocalStack** invoca a função Lambda (simula AWS Lambda)
3. **Lambda Function** valida os parâmetros de entrada
4. **Lambda Function** faz chamada para Alpha Vantage API
5. **Alpha Vantage API** retorna dados financeiros
6. **Lambda Function** processa e retorna resposta
7. **LocalStack** repassa resposta para o cliente

## ⚡ Cenários de Execução

### ✅ Cenário de Sucesso
- Parâmetro `symbol` fornecido
- API Alpha Vantage responde corretamente  
- Retorna HTTP 200 com dados da ação

### ❌ Cenário de Erro - Parâmetro Ausente
- Parâmetro `symbol` não fornecido
- Retorna HTTP 400 - "Missing parameter: symbol is required"

### ❌ Cenário de Erro - API Externa
- Erro na Alpha Vantage API (timeout, limite excedido, etc.)
- Retorna HTTP 500 - "Error fetching data from Alpha Vantage API"

## 🛠️ Como Visualizar

### GitHub/GitLab
O diagrama será renderizado automaticamente em arquivos markdown:

````markdown
```mermaid
[conteúdo do arquivo sequence-diagram.mmd]
```
````

### VS Code
Instale a extensão "Mermaid Preview" e abra o arquivo `.mmd`

### Mermaid Live Editor
Copie o conteúdo do arquivo e cole em: https://mermaid.live

### Confluence/Notion
Muitas plataformas suportam blocos Mermaid nativamente

## 📝 Dados de Exemplo

### Request
```json
{
  "symbol": "AAPL"
}
```

### Response Success
```json
{
  "statusCode": 200,
  "body": "{\"Meta Data\": {...}, \"Time Series (Daily)\": {...}}"
}
```

### Response Error
```json
{
  "statusCode": 400,
  "body": "Missing parameter: symbol is required."
}
```


