# Política de Privacidade — Caneta

**Última atualização:** 27 de maio de 2026

A Caneta ("nós", "nosso") é uma extensão para navegador que oferece assistência de escrita com inteligência artificial em português: correção gramatical, reescrita com tom, geração de respostas e extração de texto a partir de imagens.

Esta política descreve quais dados pessoais coletamos, como os usamos, com quem compartilhamos e quais são seus direitos. Estamos comprometidos com a **Lei Geral de Proteção de Dados (Lei nº 13.709/2018 — LGPD)**.

## 1. Quem somos

- **Controlador dos dados:** Luiz Fernando Guedes Winther Villela
- **CNPJ / CPF:** 152.307.567-80
- **E-mail de contato (privacidade):** luizwinther09@gmail.com
- **Encarregado (DPO):** O próprio controlador

## 2. Quais dados coletamos

### 2.1 Dados de cadastro

- **E-mail** — usado como identificador da conta e para envio de códigos de confirmação, redefinição de senha e comunicados sobre o serviço.
- **Senha** — armazenada **apenas em formato criptografado** (bcrypt). Nós nunca temos acesso à senha em texto puro.

### 2.2 Dados de cobrança (somente se você comprar créditos)

- **Nome completo**
- **CPF**
- **Telefone**

Esses dados são exigidos pelo gateway de pagamento para emitir cobranças via Pix e nota fiscal, conforme legislação tributária brasileira.

### 2.3 Conteúdo de uso

- **Textos** que você envia para correção, reescrita ou geração de resposta.
- **Imagens** que você envia para extração de texto.
- **Instruções** adicionais que você digita junto com a imagem.

Esse conteúdo é enviado aos nossos servidores e processado pelo provedor de IA descrito na seção 4.

### 2.4 Dados técnicos

- **Tokens de autenticação** (JWT) — armazenados localmente no seu navegador.
- **Saldo de créditos** e **histórico de compras** — armazenados em nossos servidores.

## 3. Como usamos seus dados

| Finalidade                                                       | Base legal (LGPD)                            |
| ---------------------------------------------------------------- | -------------------------------------------- |
| Autenticar você na sua conta                                     | Execução de contrato (art. 7º, V)            |
| Processar seu texto/imagem na IA e devolver o resultado          | Execução de contrato                         |
| Emitir cobrança via Pix e nota fiscal                            | Cumprimento de obrigação legal (art. 7º, II) |
| Enviar e-mails transacionais (códigos, confirmação de pagamento) | Execução de contrato                         |
| Prevenir fraude (bloqueio após tentativas de login falhas)       | Legítimo interesse (art. 7º, IX)             |

**Não utilizamos seu conteúdo para treinar modelos de IA.**

## 4. Compartilhamento com terceiros

Para operar o serviço, compartilhamos dados estritamente necessários com:

| Serviço                               | Dado compartilhado                   | Finalidade                     |
| ------------------------------------- | ------------------------------------ | ------------------------------ |
| **Google Gemini API** (Google LLC)    | Texto / imagem que você submete      | Processamento de IA            |
| **Hoopay** (gateway de pagamento)     | Nome, CPF, telefone, e-mail, valor   | Geração de cobrança Pix        |
| **Resend** (provedor de e-mail)       | E-mail, código, conteúdo da mensagem | Envio de e-mails transacionais |
| **MongoDB Atlas** (provedor de banco) | Todos os dados de conta              | Hospedagem do banco de dados   |

Cada um desses parceiros tem suas próprias políticas de privacidade. Não compartilhamos seus dados para fins de marketing, análise comportamental ou venda.

## 5. Armazenamento local no navegador

A extensão guarda no seu navegador (via `chrome.storage.local`):

- Tokens de autenticação (acesso e refresh)
- Seu e-mail (para preencher formulários)
- Histórico recente de gerações (últimas 30 entradas)
- Rascunhos de texto e seleções de aba (para sobreviver ao fechar/abrir a barra lateral)

Esses dados ficam **apenas no seu dispositivo** e podem ser apagados a qualquer momento removendo a extensão ou clicando em "Sair" dentro do plugin.

## 6. Tempo de retenção

- **Conta ativa:** mantemos seus dados enquanto sua conta existir.
- **Conta excluída:** dados pessoais são removidos em até 30 dias, exceto registros fiscais (notas, comprovantes de pagamento), que mantemos por **5 anos** conforme exigência legal.
- **Conteúdo enviado à IA:** não armazenamos permanentemente o texto/imagem que você envia — apenas o resultado é guardado no seu histórico local.

## 7. Segurança

- Comunicação com nossos servidores é feita exclusivamente via **HTTPS** (TLS 1.2+).
- Senhas armazenadas com hash **bcrypt**.
- Tokens de autenticação com expiração e rotação.
- Acesso ao banco de dados restrito por IP e autenticação forte.

Nenhum sistema é 100% seguro, mas adotamos medidas técnicas e administrativas razoáveis para proteger seus dados.

## 8. Seus direitos (LGPD, art. 18)

Você pode, a qualquer momento, solicitar:

- **Confirmação** de que tratamos seus dados
- **Acesso** aos seus dados
- **Correção** de dados incompletos ou desatualizados
- **Anonimização, bloqueio ou eliminação** de dados desnecessários
- **Portabilidade** dos dados
- **Eliminação** dos dados tratados com seu consentimento
- **Informação** sobre com quem compartilhamos seus dados
- **Revogação do consentimento**

Para exercer qualquer um desses direitos, envie um e-mail para **luizwinther09@gmail.com**. Responderemos em até 15 dias.

## 9. Crianças e adolescentes

O serviço não é destinado a menores de 18 anos. Se tomarmos conhecimento de que coletamos dados de um menor sem o consentimento dos responsáveis, excluiremos imediatamente.

## 10. Cookies e rastreamento

A Caneta **não utiliza cookies** e **não rastreia** sua navegação. A extensão só envia requisições aos nossos servidores quando você clica em um botão de ação dentro dela.

## 11. Transferência internacional

Alguns parceiros (Google Gemini, MongoDB Atlas, Resend) podem processar dados em servidores fora do Brasil. Garantimos que essas transferências ocorrem com mecanismos adequados de proteção, conforme o art. 33 da LGPD.

## 12. Alterações nesta política

Podemos atualizar esta política periodicamente. A data da última atualização aparece no topo. Alterações materiais serão comunicadas por e-mail.

## 13. Contato

Dúvidas, solicitações ou reclamações:
**luizwinther09@gmail.com**

Você também pode registrar uma reclamação na **Autoridade Nacional de Proteção de Dados (ANPD)** em [www.gov.br/anpd](https://www.gov.br/anpd).
