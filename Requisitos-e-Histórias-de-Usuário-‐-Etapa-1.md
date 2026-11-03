# Levantamento de Requisitos e Histórias de Usuário (Etapa 1)

Este documento descreve os requisitos funcionais e de dados para o módulo de Autenticação (Login e Cadastro), utilizando como referência a estrutura de autenticação por E-mail e Senha do **Firebase Authentication**.

---

## 1. Dados Necessários (Modelo Firebase Auth)

Para a autenticação baseada em e-mail e senha no padrão Firebase Auth (`UserCredential` / `User`), as informações levantadas são:

### Tela de Login:
* **E-mail (`email`):** Endereço de e-mail válido cadastrado pelo usuário.
* **Senha (`password`):** Senha de acesso (mínimo de 6 caracteres, padrão exigido pelo Firebase Auth).

### Tela de Cadastro:
* **Nome de Exibição (`displayName`):** Nome completo do usuário para identificação no perfil.
* **E-mail (`email`):** Endereço de e-mail único e em formato válido (`usuario@dominio.com`).
* **Senha (`password`):** Senha forte com no mínimo 6 caracteres.
* **Confirmação de Senha:** Campo de verificação na interface para garantir que o usuário não digitou a senha errada.

---

## 2. Histórias de Usuário (User Stories)

### US01 - Cadastro de Novo Usuário
* **Como** um novo usuário do aplicativo,
* **Eu quero** informar meu nome, e-mail e criar uma senha na tela de cadastro,
* **Para que** minha conta seja criada seguindo o padrão do Firebase Auth e eu possa acessar o sistema.
* **Critérios de Aceitação:**
  * Todos os campos são obrigatórios.
  * O e-mail deve conter `@` e um domínio válido.
  * A senha deve ter no mínimo 6 caracteres (regra do Firebase Auth).
  * O campo "Confirmar Senha" deve ser idêntico ao campo "Senha".

### US02 - Login com E-mail e Senha
* **Como** um usuário já cadastrado,
* **Eu quero** inserir meu e-mail e senha na tela de login,
* **Para que** minhas credenciais sejam validadas e eu entre no aplicativo.
* **Critérios de Aceitação:**
  * Não permitir envio com e-mail ou senha em branco.
  * Exibir feedback visual caso o formato do e-mail seja inválido ou a senha tenha menos de 6 caracteres.
  * Permitir ocultar/mostrar a senha digitada.

### US03 - Navegação entre Login e Cadastro
* **Como** um usuário na tela inicial (Login),
* **Eu quero** ter um botão/link para ir para a tela de Cadastro (e vice-versa),
* **Para que** eu possa alternar facilmente caso ainda não possua uma conta ou já tenha me cadastrado.