# Paleta de cores

A paleta do **ItAluga** nasce do logotipo: o verde da mata e do rio de Itacoatiara e o amarelo do sol que aparece dentro do pin. São cinco cores, organizadas em **principais** e **secundárias**, cada uma com um propósito definido na interface.

<div align="center">
  <img src="img/paleta de cores.jpeg" alt="Paleta de cores do ItAluga: Verde profundo #123B3A, Verde rio #1F6B5C, Amarelo terra #F2B84B, Verde névoa #DDEBE5 e Off-white #F6F7F2" width="900">
  <br>
  <sub>Paleta de cores do ItAluga.</sub>
</div>

## Visão geral

| Grupo | Cor | Hex | Função na interface |
| :--- | :--- | :---: | :--- |
| **Principal** | Verde profundo | `#123B3A` | Fundo de telas de entrada, barra superior, botões principais, títulos e texto |
| **Principal** | Verde rio | `#1F6B5C` | Ícones, links, indicador de etapas, estados ativos e degradê de fundo |
| **Secundária** | Amarelo terra | `#F2B84B` | Destaque de ação (*Criar conta*, *Entrar*, *Ouvir*, *Voltar pro início*) e notas |
| **Secundária** | Verde névoa | `#DDEBE5` | Cartões, campos e áreas de apoio |
| **Secundária (neutra)** | Off-white | `#F6F7F2` | Fundos claros, campos de texto e texto sobre áreas escuras |

## Significado e propósito de cada cor

### 🟢 Verde profundo · `#123B3A` (principal)
- **Significado:** confiança, segurança e solidez. É o verde da mata fechada.
- **Propósito:** é a cor que sustenta a mensagem do aplicativo, *alugar com segurança*. Aparece nos elementos mais importantes, como a barra superior, o menu inferior e os botões de continuar. Também é a cor do texto sobre fundos claros, por ter o maior contraste da paleta.

### 🟢 Verde rio · `#1F6B5C` (principal)
- **Significado:** natureza, calma e estabilidade. Remete ao rio e à região.
- **Propósito:** dá vida às telas sem competir com o verde profundo. É usado em ícones, links, no indicador de etapas do cadastro e no degradê dos fundos de entrada.

### 🟡 Amarelo terra · `#F2B84B` (secundária)
- **Significado:** energia, oportunidade e calor humano. É o sol do logotipo e a ideia da **renda extra** do locador.
- **Propósito:** chama a atenção para a **ação principal** da tela. Por ser a única cor quente, quem olha encontra rápido onde tocar. Sempre com **texto em verde profundo**.

### 🟢 Verde névoa · `#DDEBE5` (secundária)
- **Significado:** leveza e tranquilidade, como a neblina sobre o rio.
- **Propósito:** cria superfícies para agrupar informações (cartões de equipamentos, campos de recursos de apoio) sem usar branco puro, o que cansa menos a vista.

### ⚪ Off-white · `#F6F7F2` (secundária, neutra)
- **Significado:** limpeza e clareza.
- **Propósito:** fundo de campos e telas claras, e cor do texto sobre o verde profundo. Evita o branco puro (`#FFFFFF`), que causa brilho excessivo em telas.

## Justificativa: psicologia das cores e identidade da marca

| Escolha | Por quê |
| :--- | :--- |
| **Verde como cor dominante** | Na psicologia das cores, o verde está associado a confiança, segurança, equilíbrio e natureza. O ItAluga lida com um medo central dos usuários (a pessoa desconhecida e o cuidado com o equipamento), e o verde ajuda a transmitir tranquilidade |
| **Dois tons de verde** | O verde profundo dá seriedade e o verde rio dá leveza. Juntos formam a identidade regional (mata e rio) sem precisar de outras cores |
| **Amarelo como único destaque** | Cores quentes chamam atenção e sugerem ação. Usá-lo só nos botões principais evita poluição visual e guia o olhar |
| **Tons claros esverdeados e off-white** | Mantêm o conjunto suave e acolhedor, e facilitam a leitura para quem tem pouca familiaridade com aplicativos |
| **Ligação com o logotipo** | Todas as cores aparecem no pin: o verde da paisagem e da órbita, o amarelo do sol e o off-white do contorno. A interface e a marca falam a mesma língua |
| **Distinção da concorrência** | Os apps de aluguel de equipamentos do [mural de inspiração](../1-mural-de-inspiracao/README.md) usam amarelo e preto, ou azul, em visual industrial. O verde com amarelo dá ao ItAluga um clima mais **acolhedor e regional** |

## Acessibilidade: contraste e legibilidade

O contraste foi calculado pela fórmula da WCAG 2.1 e conferido no [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/). Os critérios usados:

- **Texto normal:** mínimo de **4,5:1** (nível AA). Acima de 7:1 é AAA.
- **Texto grande (a partir de 18 pt, ou 14 pt em negrito) e componentes de interface (ícones, bordas de campos):** mínimo de **3:1**.

### Combinações de texto (cor do texto sobre a cor do fundo)

| Texto | Fundo | Razão | Resultado | Teste no WebAIM |
| :--- | :--- | :---: | :---: | :---: |
| Off-white | Verde profundo | **11,39:1** | ✅ AAA | [Testar](https://webaim.org/resources/contrastchecker/?fcolor=F6F7F2&bcolor=123B3A) |
| Verde profundo | Off-white | **11,39:1** | ✅ AAA | [Testar](https://webaim.org/resources/contrastchecker/?fcolor=123B3A&bcolor=F6F7F2) |
| Verde profundo | Verde névoa | **9,98:1** | ✅ AAA | [Testar](https://webaim.org/resources/contrastchecker/?fcolor=123B3A&bcolor=DDEBE5) |
| Verde profundo | Amarelo terra | **6,85:1** | ✅ AA | [Testar](https://webaim.org/resources/contrastchecker/?fcolor=123B3A&bcolor=F2B84B) |
| Off-white | Verde rio | **5,88:1** | ✅ AA | [Testar](https://webaim.org/resources/contrastchecker/?fcolor=F6F7F2&bcolor=1F6B5C) |
| Verde rio | Off-white | **5,88:1** | ✅ AA | [Testar](https://webaim.org/resources/contrastchecker/?fcolor=1F6B5C&bcolor=F6F7F2) |
| Verde rio | Verde névoa | **5,15:1** | ✅ AA | [Testar](https://webaim.org/resources/contrastchecker/?fcolor=1F6B5C&bcolor=DDEBE5) |


### Componentes e elementos gráficos (mínimo de 3:1)

| Elemento | Fundo | Razão | Resultado |
| :--- | :--- | :---: | :---: |
| Botão amarelo | Verde profundo | **6,85:1** | ✅ |
| Ícones e bordas em verde rio | Off-white | **5,88:1** | ✅ |
| Botão amarelo | Verde rio | **3,54:1** | ✅ |
| Cartão verde névoa | Off-white | **1,14:1** | ⚠️ Não distingue sozinho: usar **borda em verde rio** ou sombra |

### Cores de estado

A paleta principal não tem uma cor própria para erro. Por isso, o estado de erro usa um vermelho de apoio, sempre junto com **ícone e mensagem**, e nunca só com cor:

| Estado | Cor | Contraste | Uso |
| :--- | :---: | :---: | :--- |
| Erro | `#B3261E` | 6,07:1 sobre Off-white; 5,32:1 sobre Verde névoa | Texto e ícone de alerta, com a mensagem do que corrigir |
| Sucesso | Verde rio `#1F6B5C` | 5,88:1 sobre Off-white | Ícone de confirmação e mensagens de conclusão |
| Aviso | Amarelo terra com texto em Verde profundo | 6,85:1 | Faixas de aviso |



### Como as cores favorecem a legibilidade

- **Todas as combinações de texto recomendadas passam de 4,5:1**, e as de maior uso (texto em verde profundo sobre fundos claros e texto off-white sobre verde profundo) passam de **9:1**, o que ajuda quem tem **baixa visão** (persona *Raimunda*).
- **Nenhuma informação depende só da cor:** erros e confirmações vêm com ícone e texto, o que ajuda quem tem daltonismo.
- **Hierarquia pela luminosidade:** o verde profundo (escuro) e o off-white (claro) são os extremos da paleta, o que garante alto contraste em qualquer tela.
- **Alto contraste:** o recurso de apoio *Alto contraste* do aplicativo pode se apoiar nos extremos da paleta, **verde profundo e off-white** (11,39:1), com o amarelo só nos botões de ação.



## Onde cada cor aparece no protótipo

| Cor | Telas |
| :--- | :--- |
| Verde profundo | Barra superior das telas de busca, menu inferior, botões *Prosseguir*, *Buscar* e *Solicitar aluguel*, títulos |
| Verde rio | Indicador de etapas do cadastro, ícones, links (*Reenviar código*, *Alterar telefone*), degradê dos fundos de entrada |
| Amarelo terra | *Criar conta*, *Entrar*, *Ouvir*, *Voltar pro início*, ícones de categoria |
| Verde névoa | Cartões de resultados, campos de recursos de apoio e de confirmar identidade |
| Off-white | Campos de texto, texto sobre verde profundo, botão *Fazer login* |

# Tipografia
 
O ItAluga usa duas fontes do [Google Fonts](https://fonts.google.com/): uma de personalidade para os **títulos** e uma de leitura confortável para o **corpo de texto**.

<div align="center">
  <img src="img/image.png" alt="Logotipo, paleta de cores e fontes do ItAluga: Cal Sans e Poppins Light" width="500"> <br>
  <sub>Logotipo, paleta e fontes do ItAluga.</sub>
</div>
 
| Uso | Fonte | Estilo | Onde aparece | Link |
| :--- | :--- | :--- | :--- | :---: |
| **Primária (títulos)** | **Cal Sans** | Peso único, forte | Títulos de tela (*Criar minha conta*, *Confirmar contato*), botões e destaques | [Google Fonts](https://fonts.google.com/specimen/Cal+Sans) |
| **Secundária (corpo de texto)** | **Poppins** | Light (leve) para textos de apoio e Regular para textos pequenos | Descrições, rótulos de campos, regras da senha, legendas e textos dos cartões | [Google Fonts](https://fonts.google.com/specimen/Poppins) |
 
## Por que Cal Sans nos títulos
 
- **Legibilidade:** as letras são grandes, abertas e de traço firme. Funcionam bem em frases curtas, como títulos e nomes de botões, e ficam fáceis de reconhecer à primeira vista, o que ajuda quem tem baixa visão.
- **Identidade visual:** o traço arredondado e encorpado combina com o logotipo, cujo nome *ItAluga* usa letras do mesmo estilo. Assim, o título de cada tela "fala" com a marca.
- **Clima:** passa a ideia de um aplicativo próximo e amigável, sem a frieza de uma fonte técnica.
- **Português:** exibe corretamente os acentos e o cedilha (*início*, *código*, *senha*, *confirmação*), como se vê nas telas do protótipo.
 
## Por que Poppins no corpo de texto
 
- **Legibilidade:** é uma fonte sem serifa com formas geométricas abertas, boa altura das letras minúsculas e espaçamento generoso, o que mantém o texto claro em telas pequenas.
- **Versatilidade:** tem vários pesos (Light, Regular, Medium, SemiBold), o que permite criar hierarquia usando só uma família.
- **Combinação com a Cal Sans:** as duas são geométricas e arredondadas. O contraste entre o título encorpado e o texto leve cria hierarquia sem precisar de uma terceira fonte.
- **Português:** suporta todos os caracteres do idioma, incluindo `ç`, `ã`, `õ` e os acentos agudo, circunflexo e grave.
 
## Hierarquia tipográfica
 
Baseada nos papéis de texto do [Material Design 3](https://m3.material.io/styles/typography/overview) (título, corpo e rótulo):
 
| Nível | Fonte e peso | Tamanho | Cor sobre fundo | Exemplo no protótipo |
| :--- | :--- | :---: | :--- | :--- |
| **Título de tela** | Cal Sans | _confirmar no Figma_ | Verde profundo sobre cartão claro (9,98:1 a 11,39:1) | *Criar minha conta*, *Recuperar senha* |
| **Botão** | Cal Sans | _confirmar no Figma_ | Off-white sobre verde profundo (11,39:1) ou verde profundo sobre amarelo (6,85:1) | *Prosseguir*, *Entrar* |
| **Corpo** | Poppins Light | mínimo 16 px | Verde profundo sobre off-white (11,39:1) | *Enviamos um código de verificação...* |
| **Rótulo de campo** | Poppins Regular ou Medium | mínimo 14 px | Verde profundo sobre cartão claro | *Nome completo*, *Telefone* |
| **Legenda e apoio** | Poppins Regular | mínimo 14 px | Verde rio sobre off-white (5,88:1) | *Reenviar código*, regras da senha |
 
> _Conferir no Figma os tamanhos reais usados e preencher a coluna **Tamanho**. Os mínimos indicados são os valores que a equipe adota como referência de acessibilidade._
 
## Tipografia e acessibilidade
 
| Aspecto | Decisão |
| :--- | :--- |
| **Tamanho mínimo** | Corpo de texto a partir de 16 px e legendas e rótulos a partir de 14 px |
| **Peso do texto pequeno** | O Light é usado em textos de tamanho confortável. Para textos pequenos (legendas, rótulos e regras da senha), usa-se **Regular**, porque o traço fino do Light perde nitidez em tamanho reduzido |
| **Espaçamento entre linhas** | Cerca de 1,4 a 1,5 vezes o tamanho da fonte nos parágrafos |
| **Sem texto em caixa-alta contínua** | Palavras em maiúsculas e minúsculas são mais fáceis de reconhecer do que blocos em caixa-alta |
| **Títulos curtos** | Frases de poucas palavras, o que evita quebras de linha nos títulos em Cal Sans |
| **Contraste** | Todas as combinações de texto seguem a tabela de contrastes acima (mínimo de 4,5:1) |
| **Texto ampliado** | O recurso de apoio *Texto ampliado* aumenta o tamanho do texto para quem precisa, a partir da tela de acessibilidade |
 
## Cor e tipografia juntas
 
| Combinação | Efeito |
| :--- | :--- |
| Título em **Cal Sans** verde profundo sobre cartão claro | Destaque da tela e alta legibilidade |
| Texto em **Poppins** verde profundo sobre off-white | Leitura confortável de instruções e descrições |
| Botão em **Cal Sans** verde profundo sobre amarelo terra | Ação principal em evidência, com contraste de 6,85:1 |
| Botão em **Cal Sans** off-white sobre verde profundo | Ação de continuar, com contraste de 11,39:1 |
| Links em **Poppins** verde rio, sublinhados | Distinguem-se do texto comum sem depender só da cor |
 
Referências: [Google Fonts](https://fonts.google.com/) · [Material Design 3: tipografia](https://m3.material.io/styles/typography/overview) · [Cal Sans](https://fonts.google.com/specimen/Cal+Sans) · [Poppins](https://fonts.google.com/specimen/Poppins)
 