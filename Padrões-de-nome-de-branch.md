# Padrões de Nome de Branch

Neste projeto, seguimos o modelo de ramificação Gitflow, que organiza o desenvolvimento em diferentes branches, cada um com um propósito específico. Este guia descreve as regras e convenções de nomenclatura para cada tipo de branch.

## Estrutura Básica do Gitflow

- **Branch Principal (Principal ou Estável):**
  A branch principal contém o código de produção mais recente e estável.

- **Branches de Suporte:**
  - `main`: Código de produção.
  - `develop`: Código em desenvolvimento (base para features e integrações).

- **Branches Secundárias:**
  - `feature`: Desenvolvimento de novas funcionalidades.
  - `release`: Preparação para uma nova versão.
  - `hotfix`: Correção urgente em produção.

---

## Padrões de Nome para Branches

### **1. Branch Principal**
- **`main`**  
  Contém o código de produção mais recente.

### **2. Branch de Desenvolvimento**
- **`develop`**  
  Base para integração de novas funcionalidades e preparação para versões futuras.

### **3. Branches de Funcionalidades (Feature Branches)**
- **Formato:** `feature/nome-da-funcionalidade`  
- **Exemplo:**  
  - `feature/login-autenticacao`  
  - `feature/api-integracao`  

Essas branches partem de `develop` e são mescladas de volta em `develop` após a conclusão.

### **4. Branches de Lançamento (Release Branches)**
- **Formato:** `release/versao`  
- **Exemplo:**  
  - `release/1.0.0`  
  - `release/2.3.1`  

Essas branches partem de `develop` e são mescladas em `main` e `develop`.

### **5. Branches de Correções Rápidas (Hotfix Branches)**
- **Formato:** `hotfix/descricao`  
- **Exemplo:**  
  - `hotfix/corrigir-login`  
  - `hotfix/ajuste-cache`  

Essas branches partem de `main` e são mescladas em `main` e `develop` após a correção.

---

## Regras Gerais

1. **Use nomes descritivos e consistentes.**
   - O nome da branch deve indicar claramente o propósito ou funcionalidade sendo desenvolvida.

2. **Use letras minúsculas e `-` para separar palavras.**
   - Evite espaços, caracteres especiais e maiúsculas.

3. **Verifique o impacto antes de mesclar.**
   - Antes de mesclar em `develop` ou `main`, garanta que o código foi revisado e testado.

4. **Delete branches antigas após o merge.**
   - Após concluir uma feature, release ou hotfix, a branch correspondente deve ser removida.

---

Seguindo essas diretrizes, mantemos um fluxo de trabalho organizado e eficiente para todos os colaboradores do projeto.