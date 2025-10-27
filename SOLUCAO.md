# Solução dos Problemas do Projeto Beer API

## Problemas Encontrados e Soluções Aplicadas

### 1. **Erro: "Unknown lifecycle phase 'build'"**

#### **Problema:**
O comando `mvn build` não é um comando válido do Maven. O erro ocorria porque "build" não é uma fase do ciclo de vida do Maven.

#### **Causa:**
Maven não possui uma fase chamada "build". As fases válidas do Maven incluem:
- `validate`, `compile`, `test`, `package`, `verify`, `install`, `deploy`, `clean`, etc.

#### **Solução:**
Usar os comandos corretos do Maven:

```bash
# Para compilar e executar testes
mvn clean test

# Para compilar e empacotar o projeto
mvn clean package

# Para compilar, empacotar e instalar no repositório local
mvn clean install

# Para executar a aplicação
mvn spring-boot:run
```

---

### 2. **Incompatibilidade do Springfox com Spring Boot 2.7.x**

#### **Problema:**
O projeto usava Springfox 3.0.0 que tem incompatibilidades com Spring Boot 2.6+ devido a mudanças no PathMatcher do Spring Framework, causando `NullPointerException` nos testes.

#### **Causa:**
- Spring Boot 2.6+ alterou a estratégia padrão de correspondência de paths
- Springfox 3.0.0 não é mais mantido ativamente e tem problemas de compatibilidade
- Dependências desatualizadas com vulnerabilidades de segurança

#### **Solução:**
Substituir **Springfox** por **SpringDoc OpenAPI**, que é:
- Mantido ativamente
- Totalmente compatível com Spring Boot 2.x e 3.x
- Sem vulnerabilidades conhecidas
- Mais simples de configurar

**Mudanças realizadas:**

1. **pom.xml** - Atualização de dependências:
   - Spring Boot: `2.3.0.RELEASE` → `2.7.18` (última versão estável da linha 2.x)
   - Lombok: Adicionada versão explícita `1.18.30`
   - MapStruct: `1.3.1.Final` → `1.5.5.Final`
   - Springfox: Removido
   - SpringDoc OpenAPI: Adicionado `1.7.0`

2. **SwaggerConfig.java** - Simplificação da configuração:
   - Removidas anotações e imports do Springfox
   - Implementada configuração moderna com SpringDoc usando OpenAPI 3.0
   - Configuração mais simples e limpa

3. **BeerControllerDocs.java** - Atualização de anotações:
   - `@Api` → `@Tag`
   - `@ApiOperation` → `@Operation`
   - `@ApiResponse(code=...)` → `@ApiResponse(responseCode=...)`
   - Imports atualizados para `io.swagger.v3.oas.annotations.*`

---

## Versões Atualizadas

| Componente | Versão Anterior | Versão Atual | Motivo |
|------------|----------------|--------------|--------|
| Spring Boot | 2.3.0.RELEASE | 2.7.18 | Correções de segurança e compatibilidade |
| Lombok | (herdada) | 1.18.30 | Compatibilidade com Java 17 |
| MapStruct | 1.3.1.Final | 1.5.5.Final | Correções e melhorias |
| Springfox | 2.9.2 / 3.0.0 | **REMOVIDO** | Descontinuado e incompatível |
| SpringDoc OpenAPI | - | 1.7.0 | **NOVO** - Substituto moderno |

---

## Comandos Maven Corretos

### Compilar o projeto:
```bash
mvn compile
```

### Compilar e executar os testes:
```bash
mvn clean test
```

### Compilar, testar e empacotar:
```bash
mvn clean package
```

### Compilar, testar, empacotar e instalar no repositório local:
```bash
mvn clean install
```

### Executar a aplicação:
```bash
mvn spring-boot:run
```

### Verificar o projeto (testes + análises):
```bash
mvn verify
```

---

## Acesso à Documentação da API

Com SpringDoc OpenAPI, a documentação Swagger está disponível em:

- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **OpenAPI JSON**: http://localhost:8080/v3/api-docs
- **OpenAPI YAML**: http://localhost:8080/v3/api-docs.yaml

---

## Benefícios das Alterações

### ✅ Segurança
- Removidas vulnerabilidades de segurança das versões antigas do Springfox
- Dependências atualizadas com patches de segurança

### ✅ Compatibilidade
- Total compatibilidade com Spring Boot 2.7.x
- Preparado para migração futura para Spring Boot 3.x

### ✅ Manutenibilidade
- SpringDoc é ativamente mantido
- Configuração mais simples e moderna
- Documentação melhorada

### ✅ Funcionalidade
- Todos os testes passando: **21 testes, 0 falhas, 0 erros**
- Build bem-sucedido
- Aplicação executando corretamente

---

## Resumo

**O que foi feito:**
1. Identificado que `mvn build` não é um comando válido do Maven
2. Atualizado Spring Boot para versão 2.7.18 (compatível e segura)
3. Substituído Springfox (descontinuado) por SpringDoc OpenAPI (moderno)
4. Atualizadas todas as dependências para versões compatíveis
5. Migradas anotações Swagger v2 para OpenAPI v3
6. Todos os testes estão passando

**Por que foi feito:**
- Corrigir o erro de comando Maven inválido
- Resolver incompatibilidades de versões
- Eliminar vulnerabilidades de segurança
- Modernizar o projeto com bibliotecas mantidas ativamente
- Garantir compatibilidade e estabilidade

**Resultado:**
✅ Projeto compilando com sucesso  
✅ Todos os testes passando  
✅ Sem erros de compilação  
✅ Sem vulnerabilidades conhecidas  
✅ Documentação da API funcionando  

