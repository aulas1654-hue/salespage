---
name: consultar-cnpj
description: Use this skill when the user wants to look up information about a Brazilian company using its CNPJ number.
tools: Bash
model: sonnet
---

# Skill: Consultar CNPJ

## Quando usar
Use esta skill sempre que o usuário fornecer um CNPJ e quiser saber 
informações sobre a empresa correspondente.

## Como executar
1. Extraia apenas os números do CNPJ fornecido (remova pontos, barras e traços)
2. Faça a consulta na API da ReceitaWS:
```bash
curl -s "https://receitaws.com.br/v1/cnpj/CNPJ_SEM_FORMATACAO"
```

3. Extraia e apresente as seguintes informações:
   - Nome da empresa
   - Nome fantasia
   - Situação cadastral (ATIVA, BAIXADA, etc.)
   - Data de abertura
   - Endereço completo
   - Atividade principal (CNAE)
   - Capital social

## Exemplo de output esperado
🏢 **NOME EMPRESA**  
📛 Nome fantasia:   
✅ Situação:   
📅 Abertura:  
📍 Endereço: 
🏭 Atividade: 
💰 Capital social: 