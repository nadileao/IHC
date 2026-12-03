# Design final

[⬅ Voltar ao TP3](../../README.md)

Este documento apresenta as telas do **ItAluga** desenvolvidas no Figma e os fluxos do protótipo interativo. As telas partem dos [sketches](../../../Design-IHC/03-prototipacao/1-sketches.md) do TP2 e seguem os [diagramas MoLIC](../../../Design-IHC/02-ideacao/5-molic.md) e os [HTAs](../../../Design-IHC/02-ideacao/4-htas.md).

🔗 **Protótipo interativo no Figma:** _COLAR AQUI O LINK_
▶ Para navegar, abra o link, clique em **Present** (▶) e use os botões do aplicativo.

## Fluxos do protótipo

| # | Fluxo | Telas | HTA | MoLIC | Sketch | Status |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: |
| 0 | [Onboarding](#0-onboarding) (tutorial de primeiro acesso) | 3 | | | | ⬜ |
| 1 | [Entrada, criar conta e login](#1-entrada-criar-conta-e-login) | 6 | HTA 1 e 2 | 1.1 e 1.2 | 1 e 3 | ✅ |
| 2 | [Recuperar senha](#2-recuperar-senha) | 4 | HTA 2 | 1.3 | 2 | ✅ |
| 3 | [Acessibilidade](#3-acessibilidade) | 4 | HTA 2 | 1.2 | 3 | ✅ |
| 4 | [Buscar e alugar equipamento](#4-buscar-e-alugar-equipamento) | 6 | HTA 5 e 6 | 3.1 | 4 | ✅ |
| 5 | [Anunciar equipamento](#5-anunciar-equipamento) | 6 | HTA 3 | 2.1 | 5 | ⬜ |

> Atualizar a coluna *Status* conforme as telas forem concluídas.

---

## 0. Onboarding

Tutorial de primeiro acesso, apresentado como fluxo separado no Figma. Cada tela traz uma ideia e um indicador de progresso.

| Tela | Mensagem |
| :-: | :--- |
| 1 | **Anuncie o que está parado.** Transforme seus equipamentos em renda extra |
| 2 | **Encontre o que precisa, perto de você.** Pesquise por categoria e veja a nota do dono |
| 3 | **Alugue com segurança.** Identidade confirmada, fotos do estado do item e avaliações |

> _Inserir aqui as telas do onboarding (`telas/0-onboarding/`) quando estiverem prontas._

---

## 1. Entrada, criar conta e login

Fluxo de entrada: o usuário vê a tela inicial, cria a conta em três etapas (dados, confirmação do telefone e senha) e entra no aplicativo.

<table>
<tr><td align="center" width="33%"><a href="img/1-inicio.png"><img src="img/1-inicio.png" alt="1. Início" width="230"></a><br><sub><b>1. Início</b></sub></td><td align="center" width="33%"><a href="img/2-criar-conta.png"><img src="img/2-criar-conta.png" alt="2. Criar conta" width="230"></a><br><sub><b>2. Criar conta</b></sub></td><td align="center" width="33%"><a href="img/3-confirmar-contato.png"><img src="img/3-confirmar-contato.png" alt="3. Confirmar contato" width="230"></a><br><sub><b>3. Confirmar contato</b></sub></td></tr>
<tr><td align="center" width="33%"><a href="img/4-definir-senha.png"><img src="img/4-definir-senha.png" alt="4. Definir senha" width="230"></a><br><sub><b>4. Definir senha</b></sub></td><td align="center" width="33%"><a href="img/5-conta-criada.png"><img src="img/5-conta-criada.png" alt="5. Conta criada" width="230"></a><br><sub><b>5. Conta criada</b></sub></td><td align="center" width="33%"><a href="img/6-login.png"><img src="img/6-login.png" alt="6. Login" width="230"></a><br><sub><b>6. Login</b></sub></td></tr>
</table>

| Tela | Elementos principais | Cena do MoLIC |
| :--- | :--- | :--- |
| Início | Logotipo, frase *Alugue e anuncie o que precisar!*, botões **Criar conta** e **Fazer login** | Identificar-me |
| Criar conta | Indicador de 3 etapas, nome completo, contato, link para os termos de uso, caixa de aceite, **Prosseguir** e *Voltar ao início* | Informar meus dados |
| Confirmar contato | Etapa 2, aviso do número que recebeu o código, campos do código, links *Reenviar código* e *Alterar telefone* | Confirmar meu contato |
| Definir senha | Etapa 3, senha e confirmação, regras da senha visíveis (mínimo de 8 caracteres, 1 maiúscula, 1 número) | Definir minha senha |
| Conta criada | Ícone de confirmação, mensagem *Conta criada!* e **Entrar** | Cadastro concluído |
| Login | Telefone, senha, *Lembrar-me*, **Entrar**, links *Recuperar senha* e *Criar conta* | Identificar-me |

---

## 2. Recuperar senha

Para quem esqueceu a senha: o usuário informa o telefone, confirma o código recebido e define uma nova senha.
![alt text]()
<table>
<tr><td align="center" width="25%"><a href="img/1-identificar-conta.png"><img src="img/1-identificar-conta.png" alt="1. Identificar conta" width="230"></a><br><sub><b>1. Identificar conta</b></sub></td><td align="center" width="25%"><a href="img/2-confirmar-codigo.png"><img src="img/2-confirmar-codigo.png" alt="2. Confirmar código" width="230"></a><br><sub><b>2. Confirmar código</b></sub></td><td align="center" width="25%"><a href="img/3-nova-senha.png"><img src="img/3-nova-senha.png" alt="3. Nova senha" width="230"></a><br><sub><b>3. Nova senha</b></sub></td><td align="center" width="25%"><a href="img/4-senha-redefinida.png"><img src="img/4-senha-redefinida.png" alt="4. Senha redefinida" width="230"></a><br><sub><b>4. Senha redefinida</b></sub></td></tr>
</table>

| Tela | Elementos principais | Cena do MoLIC |
| :--- | :--- | :--- |
| Identificar conta | Texto explicativo, campo do número de telefone e **Enviar código** | Identificar minha conta |
| Confirmar código | Aviso de envio, campos do código, links *Reenviar código* e *Alterar telefone* e **Prosseguir** | Confirmar meu contato |
| Nova senha | Nova senha e confirmação, regras da senha e **Redefinir senha** | Definir nova senha |
| Senha redefinida | Ícone de confirmação, mensagem *Senha redefinida!* e **Entrar** | Senha redefinida com sucesso |

---

## 3. Acessibilidade

No primeiro acesso, o usuário decide se quer adaptar a tela. Se escolher adaptar, seleciona os recursos, confere a prévia e aprova. O botão **Aa** permite abrir esse fluxo a qualquer momento.

<table>
<tr><td align="center" width="25%"><a href="img/1-acessibilidade.png"><img src="img/1-acessibilidade.png" alt="1. Acessibilidade" width="230"></a><br><sub><b>1. Acessibilidade</b></sub></td><td align="center" width="25%"><a href="img/2-recursos-de-apoio.png"><img src="img/2-recursos-de-apoio.png" alt="2. Recursos de apoio" width="230"></a><br><sub><b>2. Recursos de apoio</b></sub></td><td align="center" width="25%"><a href="img/3-previa.png"><img src="img/3-previa.png" alt="3. Prévia" width="230"></a><br><sub><b>3. Prévia</b></sub></td><td align="center" width="25%"><a href="img/4-equipamentos.png"><img src="img/4-equipamentos.png" alt="4. Equipamentos (botão Aa)" width="230"></a><br><sub><b>4. Equipamentos (botão Aa)</b></sub></td></tr>
</table>

| Tela | Elementos principais | Cena do MoLIC |
| :--- | :--- | :--- |
| Acessibilidade | Pergunta *Quer adaptar a tela para você?*, lista dos recursos (alto contraste, texto ampliado e leitura por voz), **Adaptar a tela** e **Manter padrão** | Decidir sobre acessibilidade |
| Recursos de apoio | Caixas de seleção para cada recurso e **Aplicar recursos** | Escolher recursos de apoio |
| Prévia | Exemplo de texto com os recursos, botão **Ouvir**, lista dos recursos ativos, **Aprovar e continuar** e link *Alterar recursos* | Conferir layout adaptado |
| Equipamentos | Botão **Aa** no topo, busca, categorias e lista de equipamentos | Pesquisar equipamentos |

---

## 4. Buscar e alugar equipamento

Fluxo do locatário: vê a tela inicial, busca o equipamento, examina os resultados e o anúncio, confirma a identidade e envia a solicitação ao locador.

<table>
<tr><td align="center" width="33%"><a href="img/1-busca.png"><img src="img/1-busca.png" alt="1. Início" width="230"></a><br><sub><b>1. Início</b></sub></td><td align="center" width="33%"><a href="img/2-busca.png"><img src="img/2-busca.png" alt="2. Busca" width="230"></a><br><sub><b>2. Busca</b></sub></td><td align="center" width="33%"><a href="img/3-resultados.png"><img src="img/3-resultados.png" alt="3. Resultados" width="230"></a><br><sub><b>3. Resultados</b></sub></td></tr>
<tr><td align="center" width="33%"><a href="img/4-detalhe.png"><img src="img/4-detalhe.png" alt="4. Detalhe do equipamento" width="230"></a><br><sub><b>4. Detalhe do equipamento</b></sub></td><td align="center" width="33%"><a href="img/5-confirmar-identidade.png"><img src="img/5-confirmar-identidade.png" alt="5. Confirmar identidade" width="230"></a><br><sub><b>5. Confirmar identidade</b></sub></td><td align="center" width="33%"><a href="img/6-aluguel-solicitado.png"><img src="img/6-aluguel-solicitado.png" alt="6. Aluguel solicitado" width="230"></a><br><sub><b>6. Aluguel solicitado</b></sub></td></tr>
</table>

| Tela | Elementos principais | Cena do MoLIC |
| :--- | :--- | :--- |
| Início | Saudação, campo de busca, categorias com ícones, *Mais alugados*, faixa *Alugue com segurança!*, passos de *Como funciona?* (Busque, Reserve, Retire ou receba) e menu inferior | Pesquisar equipamentos |
| Busca | Campo de busca, categorias, **Filtros** e **Buscar** | Pesquisar equipamentos |
| Resultados | Quantidade de resultados e lista com foto, nome, diária, nota e botão de favoritar | Examinar resultados da busca |
| Detalhe do equipamento | Fotos, nome, nota, diária, descrição e regras de uso, disponibilidade e **Solicitar aluguel** | Examinar anúncio |
| Confirmar identidade | Foto do RG/CNH, reconhecimento facial, comprovante de residência e **Prosseguir** | Confirmar minha identidade |
| Aluguel solicitado | Ícone de confirmação, mensagem *Seu pedido foi enviado para o locador*, detalhes do pedido (período, produto e total) e **Voltar pro início** | Pedir aluguel, seguido de Acompanhar resposta do locador |

---

## 5. Anunciar equipamento

Fluxo do locador: descreve o equipamento, define preços e regras, confirma a identidade (se ainda não foi validada), revisa e publica o anúncio.

> _Inserir aqui as telas de anunciar (`telas/5-anunciar/`) quando estiverem prontas._

---

## Do sketch ao design final

O design final manteve a estrutura dos sketches e acrescentou decisões a partir do mural de inspiração e da identidade visual.

| Aspecto | Sketch (TP2) | Design final |
| :--- | :--- | :--- |
| **Aparência** | Preto e branco, sem identidade | Paleta verde e amarela, logotipo, tipografia Cal Sans e Poppins |
| **Entrada** | Tela de login | Tela inicial com **Criar conta** e **Fazer login**, que apresenta a marca antes do login |
| **Código de confirmação** | 4 campos | 5 campos |
| **Login** | Telefone, senha e links | Acrescenta a opção **Lembrar-me** e o link *Criar conta* |
| **Página inicial** | Tela de busca com categorias | Tela **Olá, Usuário!** com categorias, mais alugados, faixa de segurança e *Como funciona?* |
| **Busca e resultados** | Cartões com foto, diária e nota | Cartões com foto, nome, diária, nota e favoritar, com barra superior verde |
| **Acessibilidade** | Fluxo de 4 telas com botão **Aa** | Mantido, com a tela de prévia e o botão **Ouvir** |
| **Navegação** | Menu inferior com rótulos | Menu inferior arredondado, com item ativo destacado |

## Coerência com os artefatos do TP2

| Artefato | Como aparece no design final |
| :--- | :--- |
| **Personas** | Persona *Raimunda* (baixa visão): fluxo de acessibilidade, botões grandes e texto claro. Persona *Anthony* (locador): confirmação de identidade antes de anunciar. Persona *Rafaela*: busca e aluguel de itens próximos |
| **Metamensagem** | A faixa *Alugue com segurança!* e a confirmação de identidade comunicam segurança, e o *Como funciona?* explica o passo a passo |
| **HTAs** | Cada tarefa dos HTAs 1, 2, 5 e 6 corresponde a uma sequência de telas deste documento |
| **MoLIC** | Cada tela corresponde a uma cena do diagrama, indicada nas tabelas de cada fluxo |
| **Decisão de projeto** | A identidade é confirmada só no primeiro pedido de aluguel ou no primeiro anúncio, e não no cadastro |

## Caminho de demonstração

Sequência principal ligada no protótipo para a apresentação:

1. **Início** → *Fazer login* → **Login** → **Entrar**
2. **Acessibilidade** → *Adaptar a tela* → **Recursos de apoio** → **Prévia** → *Aprovar e continuar*
3. **Início** → **Busca** → **Resultados** → **Detalhe**
4. *Solicitar aluguel* → **Confirmar identidade** → **Aluguel solicitado**

> _Conferir no Figma se todas as ligações estão configuradas e, se necessário, ajustar esta lista._
