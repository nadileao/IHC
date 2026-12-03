# Design final

Este documento apresenta as telas do **ItAluga** desenvolvidas no Figma e os fluxos do protótipo interativo. As telas partem dos [sketches](../../../Design-IHC/03-prototipacao/1-sketches.md) do TP2 e seguem os [diagramas MoLIC](../../../Design-IHC/02-ideacao/5-molic.md) e os [HTAs](../../../Design-IHC/02-ideacao/4-htas.md).

🔗 **Protótipo interativo no Figma:** [Clique aqui para acessar o ItAluga](https://www.figma.com/design/at6YckjuoaFMRR8Iks6AVu/Prototipo-ItAluga?node-id=162-539&t=748rwMgZux6tgaeQ-1)


## Fluxos do protótipo
 
| # | Fluxo | Telas | HTA | MoLIC | Sketch | Status |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: |
| 0 | [Onboarding](#0-onboarding) (tutorial de primeiro acesso) | 3 | | | | ✅ |
| 1 | [Entrada, criar conta e login](#1-entrada-criar-conta-e-login) | 6 | [HTA 1 e 2](../../Design-IHC/02-ideacao/4-htas.md#hta-1-criar-minha-conta) | [1.1 e 1.2](../../Design-IHC/02-ideacao/5-molic.md#11-criar-minha-conta-cadastro) | [1 e 3](../../Design-IHC/03-prototipacao/1-sketches.md#1-criar-conta) | ✅ |
| 2 | [Recuperar senha](#2-recuperar-senha) | 4 | [HTA 2](../../Design-IHC/02-ideacao/4-htas.md#hta-2-entrar-na-minha-conta) | [1.3](../../Design-IHC/02-ideacao/5-molic.md#13-recuperar-minha-senha) | [2](../../Design-IHC/03-prototipacao/1-sketches.md#2-recuperar-senha) | ✅ |
| 3 | [Acessibilidade](#3-acessibilidade) | 4 | [HTA 2](../../Design-IHC/02-ideacao/4-htas.md#hta-2-entrar-na-minha-conta) | [1.2](../../Design-IHC/02-ideacao/5-molic.md#12-entrar-no-sistema-e-ajustar-acessibilidade-acesso) | [3](../../Design-IHC/03-prototipacao/1-sketches.md#3-entrar-e-ajustar-acessibilidade) | ✅ |
| 4 | [Buscar e alugar equipamento](#4-buscar-e-alugar-equipamento) | 6 | [HTA 5 e 6](../../Design-IHC/02-ideacao/4-htas.md#hta-5-encontrar-um-equipamento) | [3.1](../../Design-IHC/02-ideacao/5-molic.md#31-buscar-e-alugar-equipamento) | [4](../../Design-IHC/03-prototipacao/1-sketches.md#4-buscar-e-alugar-equipamento) | ✅ |
| 5 | [Anunciar equipamento](#5-anunciar-equipamento) | 6 | [HTA 3](../../Design-IHC/02-ideacao/4-htas.md#hta-3-colocar-um-equipamento-para-alugar) | [2.1](../../Design-IHC/02-ideacao/5-molic.md#21-anunciar-equipamento) | [5](../../Design-IHC/03-prototipacao/1-sketches.md#5-anunciar-equipamento) | ✅ |

## 0. Onboarding
 
Tutorial de primeiro acesso, apresentado como fluxo separado no Figma. Cada tela traz uma ideia, uma ilustração e um indicador de progresso. O usuário pode avançar, voltar ou **pular o tutorial** a qualquer momento, e o botão **Aa** de acessibilidade fica sempre visível no canto superior.

<table>
<tr><td align="center" width="33%"><a href="img/ItAluga • Onboarding 01.png"><img src="img/ItAluga • Onboarding 01.png" alt="1. Anuncie o que está parado" width="230"></a><br><sub><b>1. Anuncie o que está parado</b></sub></td><td align="center" width="33%"><a href="img/ItAluga • Onboarding 02.png"><img src="img/ItAluga • Onboarding 02.png" alt="2. Encontre perto de você" width="230"></a><br><sub><b>2. Encontre perto de você</b></sub></td><td align="center" width="33%"><a href="img/ItAluga • Onboarding 03.png"><img src="img/ItAluga • Onboarding 03.png" alt="3. Alugue com segurança" width="230"></a><br><sub><b>3. Alugue com segurança</b></sub></td></tr>
</table>

| Tela | Mensagem | Ilustração | Botões |
| :-: | :--- | :--- | :--- |
| 1 | **Anuncie o que está parado.** Transforme seus equipamentos em renda extra de forma simples e prática | Furadeira, escada e caixa de ferramentas | **Próximo** e link *Pular tutorial* |
| 2 | **Encontre perto de você.** Pesquise por categoria e veja fotos e notas antes de alugar | Pessoa com lupa e cartões de equipamentos | **Voltar**, **Próximo** e link *Pular tutorial* |
| 3 | **Alugue com segurança.** Identidade confirmada, fotos do estado do equipamento e avaliações entre usuários | Escudo com sinal de confirmado e estrela | **Voltar** e **Começar** (em amarelo, por ser a ação final) |
 

## 1. Entrada, criar conta e login

Fluxo de entrada: o usuário vê a tela inicial, cria a conta em três etapas (dados, confirmação do telefone e senha) e entra no aplicativo.

<table>
<tr><td align="center" width="33%"><a href="img/1-inicio.png"><img src="img/1-inicio.png" alt="1. Início" width="230"></a><br><sub><b>1. Início</b></sub></td><td align="center" width="33%"><a href="img/2-criar-conta.png"><img src="img/2-criar-conta.png" alt="2. Criar conta" width="230"></a><br><sub><b>2. Criar conta</b></sub></td><td align="center" width="33%"><a href="img/3-confirmar-contato.png"><img src="img/3-confirmar-contato.png" alt="3. Confirmar contato" width="230"></a><br><sub><b>3. Confirmar contato</b></sub></td></tr>
<tr><td align="center" width="33%"><a href="img/4-definir-senha.png"><img src="img/4-definir-senha.png" alt="4. Definir senha" width="230"></a><br><sub><b>4. Definir senha</b></sub></td><td align="center" width="33%"><a href="img/5-conta-criada.png"><img src="img/5-conta-criada.png" alt="5. Conta criada" width="230"></a><br><sub><b>5. Conta criada</b></sub></td><td align="center" width="33%"><a href="img/6-login.png"><img src="img/6-login.png" alt="6. Login" width="230"></a><br><sub><b>6. Login</b></sub></td></tr>
</table>

| Tela | Elementos principais |
| :--- | :--- | 
| Início | Logotipo, frase *Alugue e anuncie o que precisar!*, botões **Criar conta** e **Fazer login** | 
| Criar conta | Indicador de 3 etapas, nome completo, contato, link para os termos de uso, caixa de aceite, **Prosseguir** e *Voltar ao início* | 
| Confirmar contato | Etapa 2, aviso do número que recebeu o código, campos do código, links *Reenviar código* e *Alterar telefone* |
| Definir senha | Etapa 3, senha e confirmação, regras da senha visíveis (mínimo de 8 caracteres, 1 maiúscula, 1 número) | 
| Conta criada | Ícone de confirmação, mensagem *Conta criada!* e **Entrar** | 
| Login | Telefone, senha, *Lembrar-me*, **Entrar**, links *Recuperar senha* e *Criar conta* | 


## 2. Recuperar senha

Para quem esqueceu a senha: o usuário informa o telefone, confirma o código recebido e define uma nova senha.

<table>
<tr><td align="center" width="25%"><a href="img/1-identificar-conta.png"><img src="img/1-identificar-conta.png" alt="1. Identificar conta" width="230"></a><br><sub><b>1. Identificar conta</b></sub></td><td align="center" width="25%"><a href="img/2-confirmar-codigo.png"><img src="img/2-confirmar-codigo.png" alt="2. Confirmar código" width="230"></a><br><sub><b>2. Confirmar código</b></sub></td><td align="center" width="25%"><a href="img/3-nova-senha.png"><img src="img/3-nova-senha.png" alt="3. Nova senha" width="230"></a><br><sub><b>3. Nova senha</b></sub></td><td align="center" width="25%"><a href="img/4-senha-redefinida.png"><img src="img/4-senha-redefinida.png" alt="4. Senha redefinida" width="230"></a><br><sub><b>4. Senha redefinida</b></sub></td></tr>
</table>

| Tela | Elementos principais | 
| :--- | :--- | 
| Identificar conta | Texto explicativo, campo do número de telefone e **Enviar código** |
| Confirmar código | Aviso de envio, campos do código, links *Reenviar código* e *Alterar telefone* e **Prosseguir** | 
| Nova senha | Nova senha e confirmação, regras da senha e **Redefinir senha** | 
| Senha redefinida | Ícone de confirmação, mensagem *Senha redefinida!* e **Entrar** | 

### Telas de erro

Se algo der errado na recuperação de senha, o usuário vê uma tela com a mensagem do erro. Essas telas foram desenhadas no Figma, mas ficam **fora do fluxo do protótipo interativo** (nenhum botão leva até elas), então estão linkadas abaixo.

| Etapa | Mensagem de erro | Tela no Figma |
| :--- | :--- | :--- |
| 1. Identificar conta | *Telefone não cadastrado ou falha no envio.* | [Ver tela](https://www.figma.com/design/at6YckjuoaFMRR8Iks6AVu/Prototipo-ItAluga?node-id=119-682) |
| 2. Confirmar código | *Código incorreto ou expirado.* | [Ver tela](https://www.figma.com/design/at6YckjuoaFMRR8Iks6AVu/Prototipo-ItAluga?node-id=119-703) |
| 3. Nova senha | *As senhas não são iguais ou fogem das regras.* | [Ver tela](https://www.figma.com/design/at6YckjuoaFMRR8Iks6AVu/Prototipo-ItAluga?node-id=119-728) |

## 3. Acessibilidade

No primeiro acesso, o usuário decide se quer adaptar a tela. Se escolher adaptar, seleciona os recursos, confere a prévia e aprova. O botão **Aa** permite abrir esse fluxo a qualquer momento.

<table>
<tr><td align="center" width="25%"><a href="img/1-acessibilidade.png"><img src="img/1-acessibilidade.png" alt="1. Acessibilidade" width="230"></a><br><sub><b>1. Acessibilidade</b></sub></td><td align="center" width="25%"><a href="img/2-recursos-de-apoio.png"><img src="img/2-recursos-de-apoio.png" alt="2. Recursos de apoio" width="230"></a><br><sub><b>2. Recursos de apoio</b></sub></td><td align="center" width="25%"><a href="img/3-previa.png"><img src="img/3-previa.png" alt="3. Prévia" width="230"></a><br><sub><b>3. Prévia</b></sub></td><td align="center" width="25%"><a href="img/4-equipamentos.png"><img src="img/4-equipamentos.png" alt="4. Equipamentos (botão Aa)" width="230"></a><br><sub><b>4. Equipamentos (botão Aa)</b></sub></td></tr>
</table>

| Tela | Elementos principais |
| :--- | :--- |
| Acessibilidade | Pergunta *Quer adaptar a tela para você?*, lista dos recursos (alto contraste, texto ampliado e leitura por voz), **Adaptar a tela** e **Manter padrão** |
| Recursos de apoio | Caixas de seleção para cada recurso e **Aplicar recursos** | 
| Prévia | Exemplo de texto com os recursos, botão **Ouvir**, lista dos recursos ativos, **Aprovar e continuar** e link *Alterar recursos* | 
| Equipamentos | Botão **Aa** no topo, busca, categorias e lista de equipamentos | 

## 4. Buscar e alugar equipamento

Fluxo do locatário: vê a tela inicial, busca o equipamento, examina os resultados e o anúncio, confirma a identidade e envia a solicitação ao locador.

<table>
<tr><td align="center" width="33%"><a href="img/1-busca.png"><img src="img/1-busca.png" alt="1. Início" width="230"></a><br><sub><b>1. Início</b></sub></td><td align="center" width="33%"><a href="img/Buscar 1 - Busca.png"><img src="img/Buscar 1 - Busca.png" alt="2. Busca" width="230"></a><br><sub><b>2. Busca</b></sub></td><td align="center" width="33%"><a href="img/3-resultados.png"><img src="img/3-resultados.png" alt="3. Resultados" width="230"></a><br><sub><b>3. Resultados</b></sub></td></tr>
<tr><td align="center" width="33%"><a href="img/4-detalhe.png"><img src="img/4-detalhe.png" alt="4. Detalhe do equipamento" width="230"></a><br><sub><b>4. Detalhe do equipamento</b></sub></td><td align="center" width="33%"><a href="img/5-confirmar-identidade.png"><img src="img/5-confirmar-identidade.png" alt="5. Confirmar identidade" width="230"></a><br><sub><b>5. Confirmar identidade</b></sub></td><td align="center" width="33%"><a href="img/6-aluguel-solicitado.png"><img src="img/6-aluguel-solicitado.png" alt="6. Aluguel solicitado" width="230"></a><br><sub><b>6. Aluguel solicitado</b></sub></td></tr>
</table>

| Tela | Elementos principais | 
| :--- | :--- | 
| Início | Saudação, campo de busca, categorias com ícones, *Mais alugados*, faixa *Alugue com segurança!*, passos de *Como funciona?* (Busque, Reserve, Retire ou receba) e menu inferior | 
| Busca | Campo de busca, categorias, **Filtros** e **Buscar** | 
| Resultados | Quantidade de resultados e lista com foto, nome, diária, nota e botão de favoritar | 
| Detalhe do equipamento | Fotos, nome, nota, diária, descrição e regras de uso, disponibilidade e **Solicitar aluguel** |
| Confirmar identidade | Foto do RG/CNH, reconhecimento facial, comprovante de residência e **Prosseguir** | 
| Aluguel solicitado | Ícone de confirmação, mensagem *Seu pedido foi enviado para o locador*, detalhes do pedido (período, produto e total) e **Voltar pro início** | 

## 5. Anunciar equipamento
 
Fluxo do locador: descreve o equipamento em seções numeradas, define preços e regras, confirma a identidade (se ainda não foi validada), acompanha a análise dos documentos, revisa e publica o anúncio.

<table>
<tr><td align="center" width="33%"><a href="img/1. MEU EQUIPAMENTO.png"><img src="img/1. MEU EQUIPAMENTO.png" alt="1. Meu equipamento" width="230"></a><br><sub><b>1. Meu equipamento</b></sub></td><td align="center" width="33%"><a href="img/2. PREÇOS E REGRAS.png"><img src="img/2. PREÇOS E REGRAS.png" alt="2. Preços e regras" width="230"></a><br><sub><b>2. Preços e regras</b></sub></td><td align="center" width="33%"><a href="img/3. CONFIRME SUA IDENTIDADE.png"><img src="img/3. CONFIRME SUA IDENTIDADE.png" alt="3. Confirmar identidade" width="230"></a><br><sub><b>3. Confirmar identidade</b></sub></td></tr>
<tr><td align="center" width="33%"><a href="img/4. DOCUMENTOS EM ANÁLISE.png"><img src="img/4. DOCUMENTOS EM ANÁLISE.png" alt="4. Documentos em análise" width="230"></a><br><sub><b>4. Documentos em análise</b></sub></td><td align="center" width="33%"><a href="img/5. REVISAR ANÚNCIO.png"><img src="img/5. REVISAR ANÚNCIO.png" alt="5. Revisar anúncio" width="230"></a><br><sub><b>5. Revisar anúncio</b></sub></td><td align="center" width="33%"><a href="img/6. ANÚNCIO ATIVO.png"><img src="img/6. ANÚNCIO ATIVO.png" alt="6. Anúncio ativo" width="230"></a><br><sub><b>6. Anúncio ativo</b></sub></td></tr>
</table>
 
| Tela | Elementos principais | 
| :--- | :--- | 
| Meu equipamento | Quatro seções numeradas: **1. Categoria** (seleção), **2. Fotos** (câmera), **3. Título e descrição** (título, descrição e arquivo) e **4. Estado de conservação** (seleção), e **Prosseguir** | 
| Preços e regras | Valor da diária, prazo máximo de locação (nº de dias), valor da caução, bairro ou local de retirada e **Prosseguir** | 
| Confirmar identidade | Foto do RG/CNH, reconhecimento facial, comprovante de residência e **Prosseguir** (mesma tela do fluxo de aluguel, pedida só na primeira vez) | 
| Documentos em análise | Título *Documentos em análise*, situação de cada item (documento, selfie e comprovante em análise) | 
| Revisar anúncio | Foto do equipamento, categoria, quantidade de fotos, preço da diária, retirada, **Confirmar e ativar** e link *Alterar informações* | 
| Anúncio ativo | Ícone de confirmação, mensagem *Seu anúncio já está visível para os locatários*, cartão do anúncio (foto, nome e diária) e **Concluir** |

## 6. Perfil e Conta

Acessada pela barra de navegação inferior, a tela de perfil exibe os dados básicos do usuário e centraliza atalhos para ajustes de acessibilidade, suporte e gerenciamento da sessão.

| <img width="276" height="598" alt="Captura de tela 2026-12-03 113021" src="https://github.com/user-attachments/assets/0b4507dc-1b6a-4d46-a331-9a5c47006fd7" /> |
| :---: |
| **1. Perfil** |

| Tela | Elementos principais |
| :--- | :--- |
| Perfil | Avatar e saudação (*Olá, Usuário!*), telefone cadastrado, seção **Minha conta** com opções (**Acessibilidade**, **Ajuda e tutorial**, **Trocar de conta** e **Sair da conta**) e barra de navegação inferior |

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

