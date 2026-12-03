# Inspeção de Usabilidade, Comunicabilidade e Coerência Visual — ItAluga

## 1. Visão geral

A inspeção foi realizada no protótipo do ItAluga, considerando 33 quadros distribuídos em 9 imagens, correspondentes a 32 telas distintas. A tela A1 aparece repetida em dois arquivos.

A análise considera os seguintes aspectos:

- **Usabilidade:** facilidade de utilização e compreensão das funcionalidades.
- **Comunicabilidade:** clareza das mensagens, instruções e elementos da interface.
- **Coerência visual:** padronização de cores, tipografia, botões, campos e componentes.
- **Heurísticas de Nielsen:** identificação das heurísticas aplicadas e dos pontos que podem ser melhorados.
- **Acessibilidade:** contraste, tamanho dos elementos interativos e alternativas para tecnologias assistivas.
- **Signos metalinguísticos:** elementos visuais que explicam ou reforçam o significado de mensagens e ações.

## 2. Análise das telas

### 2.1. Onboarding — O1, O2 e O3

As telas de apresentação utilizam uma ideia principal por etapa, facilitando a compreensão do propósito do aplicativo.

- **O1:** apresenta a possibilidade de anunciar equipamentos. A ilustração de ferramentas reforça visualmente a mensagem. Os botões permitem avançar ou pular o tutorial.
- **O2:** apresenta a busca por equipamentos próximos. A ilustração de uma pessoa com lupa reforça a ideia de pesquisa.
- **O3:** apresenta a proposta de segurança. O escudo com sinal de confirmação representa proteção e confiança. O botão "Começar" indica a ação principal.

As três telas mantêm o mesmo padrão de cores, tipografia, ilustrações e indicadores de progresso. O botão de acessibilidade também está presente.

**Acessibilidade:** o texto verde sobre o fundo claro apresenta bom contraste. O link para pular o tutorial possui uma área de interação pequena e pode ser ampliado.

![Telas de onboarding O1, O2 e O3](img/telas1.png)

### 2.2. Acessibilidade — A1, A2, A3 e A4

- **A1:** pergunta se o usuário deseja adaptar a interface, oferecendo as opções "Adaptar a tela" e "Manter padrão". A mensagem deixa clara a finalidade da escolha.
- **A2:** apresenta as opções de alto contraste, texto ampliado e leitura por voz. Os cartões permitem selecionar os recursos desejados.
- **A3:** apresenta uma prévia das adaptações escolhidas, com opção de ouvir o texto e confirmar ou alterar as configurações.
- **A4:** apresenta uma tela de equipamentos com acesso às configurações de acessibilidade pelo botão "Aa".

Os cartões, ícones e textos ajudam a explicar a finalidade de cada recurso. A prévia em A3 permite reconhecer o resultado das configurações antes de utilizá-las.

**Acessibilidade:** as caixas de seleção de A2 são pequenas e podem ter sua área clicável ampliada. O botão de alteração em A3 também pode ser aumentado.

![Telas de acessibilidade A1, A2, A3 e A4](img/telas4.png)

### 2.3. Entrada e cadastro — C0, C1, C2, C3 e C4

- **C0:** apresenta as opções de criar uma conta ou fazer login. A mensagem de boas-vindas e o elemento de localização contextualizam a proposta do aplicativo.
- **C1:** apresenta a primeira etapa do cadastro, com campos para nome e contato, além da aceitação dos termos.
- **C2:** solicita a confirmação do contato por meio de um código de cinco dígitos. A mensagem informa para onde o código foi enviado.
- **C3:** apresenta a definição de senha e as regras necessárias para sua criação.
- **C4:** confirma a criação da conta por meio de um ícone de confirmação e uma mensagem de sucesso.

O indicador de etapas em C1, C2 e C3 permite acompanhar o progresso do cadastro. Os campos e botões seguem um padrão visual semelhante.

**Acessibilidade:** os botões amarelos com texto branco apresentam baixo contraste. Recomenda-se utilizar texto verde-escuro nesses botões. A caixa de seleção dos termos também pode ter sua área de interação ampliada.

![Telas de entrada e cadastro C0, C1, C2, C3 e C4](img/telas2-1.png)

### 2.4. Login e recuperação de senha — L1, R1, R2, R3 e R4

- **L1:** apresenta os campos de telefone e senha, a opção "Lembrar-me" e os links para recuperação de senha e criação de conta.
- **R1:** solicita o número de telefone para identificar a conta.
- **R2:** apresenta os campos para inserir o código de verificação e as opções de reenviar o código ou alterar o telefone.
- **R3:** permite definir uma nova senha, apresentando as regras necessárias.
- **R4:** confirma que a senha foi redefinida com sucesso.

As telas mantêm uma estrutura semelhante à do cadastro, facilitando o reconhecimento dos campos e das ações.

**Acessibilidade:** os textos dos campos de login apresentam contraste reduzido. Os links e a caixa de seleção de L1 possuem áreas de interação pequenas. Também seria útil oferecer uma opção para visualizar a senha digitada.

![Tela de login e recuperação de senha L1, R1, R2, R3 e R4](img/telas3-1.png)

### 2.5. Estados de erro — E1, E2 e E3

- **E1:** apresenta uma mensagem informando que o telefone não foi cadastrado ou que ocorreu uma falha no envio.
- **E2:** informa que o código inserido está incorreto ou expirado, oferecendo opções para reenviar o código ou alterar o telefone.
- **E3:** informa que as senhas não correspondem ou não atendem às regras estabelecidas.

Os ícones de alerta e as mensagens ajudam a identificar a ocorrência de erros. Entretanto, algumas mensagens apresentam mais de uma possível causa, dificultando a identificação do problema específico.

A apresentação visual dos erros utiliza painéis cinzas, que não se destacam suficientemente dos demais elementos. Uma cor de alerta, acompanhada de ícone e mensagem textual, tornaria a comunicação mais clara.

![Telas de erro E1, E2 e E3](img/telas3-2.png)

### 2.6. Tela principal e perfil — H1 e P1

- **H1:** apresenta a barra de pesquisa, categorias de equipamentos, itens mais alugados e a opção "Como funciona?". O banner de segurança reforça a preocupação do aplicativo com as transações.
- **P1:** apresenta opções de acessibilidade, ajuda e tutorial, troca de conta e saída da conta.

A barra de navegação inferior utiliza ícones para representar as principais áreas do aplicativo. O destaque circular indica a seção atualmente selecionada.

**Acessibilidade:** alguns textos de categorias e avaliações são pequenos. Os ícones amarelos sobre o fundo claro apresentam contraste reduzido, embora estejam acompanhados de textos. Recomenda-se também incluir descrições acessíveis para os ícones e imagens.

![Tela principal H1 e perfil P1](img/telas2-2.png)

### 2.7. Fluxo de aluguel — B1, B2, B3, B4 e B5

- **B1:** apresenta a busca por equipamentos, categorias e filtros. A tela permite iniciar uma pesquisa, mas não apresenta buscas recentes ou opções de filtros já selecionadas.
- **B2:** apresenta os resultados da pesquisa, com imagens, preços, avaliações e opção de favoritar. Alguns títulos aparecem cortados.
- **B3:** apresenta os detalhes do equipamento, incluindo imagens, preço, regras e disponibilidade. Entretanto, não apresenta uma seleção de datas para o aluguel.
- **B4:** solicita a confirmação da identidade por meio de documento, reconhecimento facial e comprovante de endereço. Os ícones reforçam os tipos de informações solicitadas.
- **B5:** confirma a solicitação de aluguel e apresenta um resumo do pedido, incluindo equipamento, período e valor total.

O fluxo utiliza uma sequência de telas que permite compreender as etapas da solicitação. O resumo em B5 funciona como uma confirmação das informações do pedido.

**Acessibilidade:** os botões principais apresentam bom contraste, mas alguns ícones de favoritos possuem áreas de interação pequenas. As imagens dos equipamentos devem possuir descrições alternativas. Também seria importante apresentar uma forma de acompanhar ou cancelar a solicitação.

![Telas do fluxo de aluguel B1, B2, B3, B4 e B5](img/telas5.png)

### 2.8. Fluxo de anúncio — N1, N2, N3, N4 e N5

- **N1:** solicita informações sobre o equipamento, como categoria, fotos, título, descrição e estado de conservação.
- **N2:** solicita informações sobre preço, prazo máximo, caução e local de retirada.
- **N3:** apresenta novamente a etapa de confirmação de identidade, utilizando os mesmos elementos visuais de B4.
- **N4:** apresenta uma revisão das informações do anúncio, permitindo confirmar ou alterar os dados.
- **N5:** confirma a publicação do anúncio e apresenta um cartão com o equipamento anunciado.

O fluxo utiliza campos numerados, exemplos de preenchimento e ícones de câmera e arquivos para indicar os tipos de informação solicitados.

Em N4, algumas informações apresentadas não correspondem completamente aos campos preenchidos anteriormente. Também é importante apresentar o valor da diária no cartão de N5.

**Acessibilidade:** alguns textos de exemplo nos campos apresentam contraste reduzido. Recomenda-se escurecê-los e ampliar os elementos interativos menores.

![Telas do fluxo de anúncio N1, N2 e N3](img/telas6-1.png)

![Telas do fluxo de anúncio N4 e N5](img/telas6-2.png)

## 3. Coerência visual

O protótipo apresenta uma identidade visual consistente, baseada principalmente nas seguintes cores:

| Cor | Código | Utilização |
|---|---|---|
| Verde-escuro | `#123B3A` | Títulos e ações principais |
| Verde | `#1F6B5C` | Links, rótulos e indicadores |
| Amarelo | `#F2B84B` | Botões principais e destaques |
| Branco levemente acinzentado | `#F6F7F2` | Fundos |
| Verde-claro | `#DDEBE5` | Cartões e áreas de conteúdo |

Também existe padronização nos botões arredondados, campos de preenchimento, cartões e cabeçalhos.

Apesar disso, foram identificadas algumas diferenças entre telas:

- A identificação do telefone varia entre "Telefone", "Contato" e "Número de telefone".
- Os painéis cinzas utilizados em algumas telas não seguem a paleta visual predominante.
- As estrelas de avaliação aparecem preenchidas em algumas telas e apenas contornadas em outras.
- A navegação de retorno não está presente em todas as etapas.
- Alguns campos possuem fundo branco, enquanto outros utilizam o fundo claro predominante.
- A tela A4 apresenta uma organização diferente da tela principal H1.

A padronização desses elementos ajudaria a manter uma experiência visual mais uniforme.

## 4. Heurísticas de Nielsen

### Heurística 1 — Visibilidade do estado do sistema

O protótipo apresenta indicadores de progresso no onboarding e no cadastro, quantidade de resultados em B2 e mensagens de sucesso em C4, R4, B5 e N5.

**Ponto de melhoria:** incluir indicadores de carregamento durante pesquisas, envio de códigos e solicitações de aluguel.

### Heurística 2 — Compatibilidade entre o sistema e o mundo real

O aplicativo utiliza termos cotidianos, imagens de ferramentas, valores em reais e informações relacionadas ao aluguel de equipamentos.

**Ponto de melhoria:** explicar termos como "caução", "locador" e "locatário", que podem não ser conhecidos por todos os usuários.

### Heurística 3 — Controle e liberdade do usuário

As opções de voltar, pular tutorial, alterar telefone e modificar informações do anúncio permitem corrigir escolhas e retornar a etapas anteriores.

**Ponto de melhoria:** disponibilizar uma opção de cancelamento da solicitação de aluguel e melhorar a navegação de retorno em C1 e L1.

### Heurística 4 — Consistência e padronização

Botões, campos, cartões e cabeçalhos seguem padrões visuais semelhantes. As telas de recuperação de senha também reutilizam elementos do cadastro.

**Ponto de melhoria:** padronizar os nomes dos campos, os ícones de avaliação e os fundos dos componentes.

### Heurística 5 — Prevenção de erros

As regras de senha, a confirmação de senha, a aceitação dos termos e a revisão do anúncio ajudam a evitar erros. O resumo do pedido em B5 também permite conferir as informações antes de concluir a solicitação.

**Ponto de melhoria:** apresentar seleção de datas no aluguel e utilizar máscaras nos campos de telefone.

### Heurística 6 — Reconhecimento em vez de memorização

As categorias possuem ícones e textos, os campos apresentam instruções e o resumo de B5 permite consultar as informações do pedido.

**Ponto de melhoria:** incluir rótulos textuais na barra de navegação inferior e apresentar buscas recentes em B1.

### Heurística 7 — Flexibilidade e eficiência de uso

Atalhos para categorias, opção de favoritar, botão para reenviar código e acesso rápido à acessibilidade facilitam algumas ações.

**Ponto de melhoria:** permitir salvar filtros de pesquisa e apresentar claramente as opções disponíveis em B1.

### Heurística 8 — Estética e design minimalista

As telas apresentam uma quantidade controlada de informações, com formulários divididos em etapas e uma ação principal bem destacada.

**Ponto de melhoria:** evitar que títulos de equipamentos sejam cortados em B2.

### Heurística 9 — Ajuda para reconhecer, diagnosticar e recuperar erros

As telas E1, E2 e E3 apresentam mensagens de erro acompanhadas de ícones de alerta, permitindo reconhecer problemas durante a recuperação de senha.

**Ponto de melhoria:** diferenciar visualmente os erros, indicar o campo que precisa ser corrigido e apresentar mensagens específicas para cada situação. Também faltam estados de erro no login, cadastro e pesquisa.

### Heurística 10 — Ajuda e documentação

O aplicativo apresenta a opção "Como funciona?", instruções durante o cadastro, explicações sobre confirmação de identidade e a seção "Ajuda e tutorial" no perfil.

**Ponto de melhoria:** explicar a necessidade do envio de documentos e esclarecer termos como "caução" e "prazo máximo".

## 5. Signos metalinguísticos

Os signos metalinguísticos são elementos da interface que ajudam o usuário a compreender o significado de mensagens, ações e estados do sistema.

| Elemento | Tela | Significado comunicado |
|---|---|---|
| Ilustrações e títulos | O1, O2 e O3 | Explicam as funcionalidades do aplicativo. |
| Indicadores de progresso | O1, O2, O3 e C1–C3 | Indicam a etapa atual do processo. |
| Ícone "Aa" | A1, A3 e A4 | Representa as opções de acessibilidade. |
| Ícone de reprodução | A3 | Indica a possibilidade de ouvir o texto. |
| Ícone de confirmação | C4, R4, B5 e N5 | Representa a conclusão de uma ação. |
| Mensagem de envio do código | C2 e R2 | Informa o destino do código de verificação. |
| Regras de senha | C3 e R3 | Explicam os requisitos para criar uma senha. |
| Ícone de link externo | C1 | Indica que o acesso abrirá um conteúdo externo. |
| Ícones de alerta | E1, E2 e E3 | Indicam a ocorrência de um erro. |
| Banner de segurança | H1 | Reforça a preocupação com a segurança. |
| Ícones de ferramentas e categorias | H1 e B1 | Representam os tipos de equipamentos disponíveis. |
| Estrelas de avaliação | B2 e B3 | Representam a avaliação dos equipamentos ou anunciantes. |
| Coração | B2 e B3 | Representa a ação de favoritar. |
| Ícone de calendário | B3 | Representa informações relacionadas à disponibilidade. |
| Ícones de documentos e reconhecimento facial | B4 e N3 | Indicam os tipos de identificação solicitados. |
| Círculo de destaque na navegação | H1 e P1 | Indica a seção atualmente selecionada. |
| Borda pontilhada | B5 | Representa um comprovante ou resumo do pedido. |
| Ícones de câmera e arquivo | N1 | Indicam as formas de adicionar imagens e documentos. |

As cores também participam dessa comunicação: o verde-escuro representa ações principais, o amarelo destaca elementos importantes e o verde-claro identifica áreas de conteúdo. Nas telas de erro, entretanto, os painéis cinzas não diferenciam suficientemente o estado de alerta dos demais componentes.

## 6. Considerações de acessibilidade

### Contraste

Foram observadas diferenças de contraste entre os elementos da interface.

- Texto branco sobre botões amarelos: aproximadamente **1,8:1**, dificultando a leitura.
- Rótulos verdes nos campos de login: aproximadamente **2,2:1 a 2,4:1**.
- Verde sobre painel cinza: aproximadamente **4,49:1**.
- Verde-escuro sobre fundo claro: aproximadamente **11,4:1**, oferecendo boa legibilidade.
- Texto branco sobre verde-escuro: aproximadamente **12,3:1**.
- Verde-escuro sobre amarelo: aproximadamente **6,85:1**.

Recomenda-se utilizar texto verde-escuro nos botões amarelos, escurecer os rótulos e melhorar o contraste dos textos de exemplo.

### Tamanho dos elementos interativos

Alguns componentes apresentam áreas de interação pequenas:

- Caixas de seleção.
- Links de navegação.
- Ícones de favoritos.
- Botões de retorno.
- Botões de acessibilidade em algumas telas.

Recomenda-se ampliar suas áreas clicáveis, facilitando a utilização em dispositivos móveis.

### Textos e tecnologias assistivas

Alguns textos de categorias, avaliações e regras de preenchimento são pequenos. Também é importante considerar:

- Adicionar descrições alternativas às imagens dos equipamentos.
- Identificar os ícones de ação com nomes acessíveis.
- Manter rótulos visíveis nos campos de preenchimento.
- Permitir ampliação do texto.
- Manter uma ordem de navegação coerente para leitores de tela.
- Utilizar teclado numérico nos campos de telefone e código.
- Oferecer opção para visualizar a senha digitada.

## 7. Ajustes identificados

Com base na inspeção, os principais pontos que podem ser melhorados são:

1. Melhorar o contraste dos textos nos botões amarelos e nos campos de login.
2. Padronizar cores, rótulos, ícones e elementos de navegação.
3. Adicionar indicadores de carregamento e mensagens de erro mais específicas.
4. Incluir seleção de datas no fluxo de aluguel.
5. Melhorar a apresentação das informações na revisão do anúncio e no cartão de anúncio publicado.
6. Explicar melhor a necessidade de envio de documentos e termos específicos do aluguel.
7. Ampliar as áreas de interação dos elementos pequenos.
8. Adicionar descrições alternativas às imagens e identificação acessível aos ícones.
