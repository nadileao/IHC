# Inspeção de Usabilidade, Comunicabilidade e Coerência Visual — ItAluga

**Data:** 3 de dezembro de 2026  
**Responsável:** Renato

O protótipo do ItAluga (30 telas em 5 fluxos) tem boa coerência visual e atende bem às heurísticas H1, H4, H6 e H8; as falhas mais graves são o contraste dos botões laranja (1,8:1), os erros sem cor própria, ausentes em login, cadastro e busca, e a falta de seleção de datas.

## 1. Escopo e método

Inspeção de especialista (avaliação heurística, conforme o material da aula) sobre 30 telas do protótipo: as 17 imagens numeradas (T1–T17) e 13 telas dos quadros do Figma (acessibilidade A1–A4, erros E1–E3 e anunciar N1–N6), usando as 10 heurísticas de Nielsen e a escala de severidade 0–4.

Contraste e tamanhos foram medidos por amostragem de pixels nas imagens (WCAG 2.2, nível AA); tamanhos em px equivalem a ≈ pt (tela de ≈ 380 px para 393 pt). Por serem imagens estáticas, loading e foco do teclado não aparecem e são tratados como lacunas. Os quadros do Figma estão em escala menor (≈ 0,57 da tela real), então as medidas deles são aproximadas.

Os achados foram cruzados com a documentação do projeto (paleta, tipografia, ícones, mural e design final). O onboarding ainda não consta nas imagens.

### 1.1 Telas avaliadas

| Tela | Conteúdo | Fluxo |
|:---:|---|---|
| T1 | Boas-vindas (Criar conta / Fazer login) | Entrada |
| T2 | Login | Entrada |
| T3 | Criar conta, passo 1/3: nome, contato, termos | Cadastro |
| T4 | Confirmar contato, passo 2/3: código de 5 dígitos | Cadastro |
| T5 | Definir senha, passo 3/3 | Cadastro |
| T6 | Conta criada! | Cadastro |
| T7 | Home (após cadastro) | Principal |
| T8 | Recuperar senha: informar telefone | Recuperação |
| T9 | Recuperar senha: código de verificação | Recuperação |
| T10 | Recuperar senha: nova senha | Recuperação |
| T11 | Senha redefinida! | Recuperação |
| T12 | Home (após redefinição; mesma tela da T7 com espaçamento diferente) | Principal |
| T13 | Busca: categorias e filtros | Aluguel |
| T14 | Resultados da busca ("Martelete", 12 resultados) | Aluguel |
| T15 | Detalhe do produto (Martelete SDS) | Aluguel |
| T16 | Confirme sua identidade | Aluguel |
| T17 | Aluguel solicitado! | Aluguel |

### 1.2 Telas adicionais dos quadros do Figma

| Tela | Conteúdo | Fluxo |
|:---:|---|---|
| A1 | Acessibilidade: "Quer adaptar a tela para você?" | Acessibilidade |
| A2 | Recursos de apoio: alto contraste, texto ampliado, leitura por voz | Acessibilidade |
| A3 | Prévia com botão Ouvir | Acessibilidade |
| A4 | Equipamentos, com o botão Aa no cabeçalho | Acessibilidade |
| E1 | Recuperar senha com erro de telefone | Erros |
| E2 | Confirmar contato com erro de código | Erros |
| E3 | Nova senha com erro de senha | Erros |
| N1 | Meu equipamento: categoria, fotos, título, estado | Anunciar |
| N2 | Preços e regras: diária, prazo, caução, local | Anunciar |
| N3 | Confirme sua identidade | Anunciar |
| N4 | Documentos em análise | Anunciar |
| N5 | Revisar anúncio | Anunciar |
| N6 | Anúncio ativo | Anunciar |

## 2. Coerência visual

O app tem identidade única em todas as telas: verde-floresta, laranja de destaque, off-white e cantos bem arredondados. Os padrões abaixo se repetem sem variação relevante.

### 2.1 Padrões visuais

| Elemento | Padrão observado | Telas |
|---|---|---|
| Paleta | Verde profundo `#123B3A` (ações, títulos), verde rio `#1F6B5C` (ícones, links, etapas), amarelo terra `#F2B84B` (ação principal e categorias), off-white `#F6F7F2` (fundo), verde névoa `#DDEBE5` (cards) | Todas |
| Tipografia | Cal Sans nos títulos e botões; Poppins (Light/Regular) no corpo, rótulos e regras | Todas |
| Botão primário | Formato pílula, 262×42 px, texto em negrito: laranja sobre gradiente verde, verde-escuro sobre fundo claro | T1–T6, T8–T11, T15–T17 |
| Campos | Fundo off-white, borda verde fina, cantos arredondados, rótulo verde acima | T2–T5, T8–T10 |
| Cabeçalho | Gradiente com logo nas telas de acesso; faixa verde-escuro com seta e título dentro do app | T2–T5, T8–T10 / T7, T13–T16 |
| Cards | Cantos arredondados, sombra suave, verde-claro (produtos e itens de identidade) | T7, T12, T14, T16 |
| Sucesso | Gradiente verde, círculo grande com check, mensagem curta, botão laranja | T6, T11, T17 |
| Navegação inferior | Barra verde-escuro flutuante com 5 ícones; item ativo em círculo claro | T7, T12–T15 |

### 2.2 Inconsistências encontradas

- Termo do telefone varia: "Telefone" (T2), "Contato" (T3), "número" (T4) e "Número de telefone" (T8).
- Tom do texto varia: "Voltar ao início" (T3–T5, T9, T10) e "Voltar pro início" (T17).
- Painel cinza fora da paleta: o painel `#D9D9D9` de T3–T5 e T8–T10 não consta na paleta oficial e não aparece em nenhuma outra tela, onde o fundo é off-white `#F6F7F2`.
- Estrela de avaliação: preenchida e laranja na Home (T7, T12), só contorno em T14 e T15; o dicionário de ícones do projeto define a estrela em contorno.
- Navegação de retorno: T3 e T8 não têm o mesmo par seta + "Voltar ao início" das demais telas; T17 mantém a seta após o envio.
- Home duplicada: T7 e T12 diferem em cerca de 30 px de espaçamento vertical.

### 2.3 Divergências em relação à documentação do próprio projeto

- Botões amarelos sem o texto prescrito: a paleta manda usar o amarelo "sempre com texto em verde profundo" (6,85:1), mas T1, T2, T6, T11, T17 e N6 mostram texto branco (1,8:1); só o botão Ouvir (A3) e os selos "em análise" (N4) seguem a regra (6,8:1).
- Tamanhos mínimos da tipografia: o projeto adota 16 px no corpo e 14 px em rótulos, mas categorias, notas e regras de uso (T7, T12–T15) ficam em ≈ 10–12 px.
- Menu inferior sem rótulos: o sketch do TP2 tinha rótulos; o design final ficou só com ícones.
- Botão Aa em uma só tela: o Aa aparece só na tela Equipamentos (A4); Home (T7, T12), Busca e Resultados não o têm.
- Campo de código: 5 caixas em T4 e T9, mas 4 em E2.
- Fluxo de erro diferente do normal: E2 e E3 têm os títulos "Confirmar contato" e "Nova senha" dentro de "Recuperar senha"; E1 diz "Telefone" e T8 "Número de telefone"; E3 diz "Min. 8 caracteres" e T10 "No mínimo 8 caracteres"; só E1 tem exemplo no campo.
- Busca e cards: o campo de busca diz "Buscar ferramentas, máquinas..." (T7), "Buscar equipamentos" (T13) e "Buscar equipamento" (A4); os cards de A4 não têm nota nem coração, os de T14 têm.
- Itens de identidade: N4 usa "Documento, Selfie, Comprovante", enquanto T16 e N3 usam "Foto do RG/CNH, Reconhecimento facial, Comprovante de residência".
- Banner de erro cinza: E1 a E3 usam `#BDBDBD`, cor fora da paleta, em vez do vermelho `#B3261E` definido pelo projeto.

## 3. Heurísticas de Nielsen aplicadas

### Heurística 1 – Visibilidade do estado do sistema

O stepper 1-2-3 mostra em que etapa do cadastro o usuário está (T3–T5); o item ativo da barra inferior fica em círculo claro (T7, T12–T15); "12 resultados" confirma a busca (T14); os pontos do carrossel indicam a imagem atual (T15); os checks grandes de T6, T11 e T17 confirmam a conclusão. Os selos "em análise" e o ícone "…" mostram o andamento da verificação (N4).

**Lacuna:** não há loading ao enviar código, buscar ou solicitar aluguel.

### Heurística 2 – Compatibilidade com o mundo real

Linguagem cotidiana ("Alugue e anuncie o que precisar!", "Retire ou receba", "/dia"); categorias com ícones de furadeira, cortador de grama e betoneira; preço em R$ por dia; datas no formato brasileiro "25/11 – 30/11"; telefone com DDD (92).

**Lacuna:** "locador" (T17) e "Contato" (T3) são termos menos familiares.

### Heurística 3 – Controle e liberdade do usuário

Seta de voltar no cabeçalho de T4, T5, T8–T10 e T13–T16; "Voltar ao início" nos fluxos longos; "Alterar telefone" corrige o número errado sem reiniciar (T4, T9); "Lembrar-me" evita novo login (T2). A1 oferece "Manter padrão", A3 mostra uma prévia antes de aplicar os recursos e N5 oferece "Alterar informações".

**Lacuna:** não há como cancelar a solicitação em T17.

### Heurística 4 – Consistência e padrões

Botões, campos, cabeçalhos, cards e telas de sucesso repetem o mesmo desenho (seção 2); a recuperação de senha (T8–T10) reaproveita o layout do cadastro (T3–T5), incluindo os 5 campos do código; ícones do mundo real (lupa, coração, "+", pessoa, casa) seguem convenções de apps.

**Lacuna:** variações de rótulo e de estrela (seção 2).

### Heurística 5 – Prevenção de erros

As regras da senha aparecem antes da digitação (T5, T10); "Confirmar senha" evita erro de digitação; o checkbox de termos exige aceite explícito (T3); o código em casas separadas guia o formato (T4, T9); o total do pedido aparece em T17. A3 (prévia) e N5 (revisar anúncio) pedem conferir antes de confirmar, e N2 traz exemplos nos campos ("Ex: bairro").

**Lacuna:** sem máscara de telefone, sem seleção de datas em T15.

### Heurística 6 – Reconhecer em vez de relembrar

Categorias visíveis com ícone e rótulo (T7, T13); "Como funciona?" mostra os 3 passos na Home; o número de telefone é repetido em T4; T17 resume período, produto e total sem o usuário lembrar de T15; cada item de T16 tem ícone + texto.

**Lacuna:** a barra inferior só tem ícones (o sketch do TP2 tinha rótulos), e a T13 não mostra buscas recentes.

### Heurística 7 – Flexibilidade e eficiência de uso

Atalhos por categoria na Home e na Busca; "Ver todos" nos mais alugados; coração para favoritar direto na lista (T14); "Lembrar-me" (T2); "Reenviar código". O botão Aa (A4) reabre as adaptações a qualquer momento.

**Lacuna:** sem filtros salvos; a identidade, por decisão de projeto, só é pedida no primeiro aluguel, o que é coerente se T16 não reaparecer depois.

### Heurística 8 – Estética e design minimalista

Uma ação principal por tela; formulários curtos de 2 campos (T3, T5, T10) divididos em passos; T13 e T16 têm poucos elementos; a Home destaca busca, categorias e mais alugados.

**Lacuna:** títulos truncados em T14 ("Martelete 22...", "Martelete Pr...") escondem informação útil.

### Heurística 9 – Ajudar a reconhecer, diagnosticar e corrigir erros

É o ponto mais fraco. O protótipo prevê recuperação de senha completa (T8–T11) e "Reenviar código", mas só E1–E3 mostram erro, com banner no topo, ícone de alerta e texto, sem destacar o campo. Login, cadastro, busca e aluguel não têm erro. As mensagens juntam duas causas ("não cadastrado ou falha no envio"; "não são iguais ou fogem das regras") e não dizem qual ocorreu. A paleta do projeto define o vermelho `#B3261E` (6,07:1 sobre off-white), mas os banners usam cinza `#BDBDBD`.

### Heurística 10 – Ajuda e documentação

Ajuda embutida na tarefa, sem manual externo: "Como funciona?" (T7), instrução curta no topo de cada passo (T4, T8, T9, T16), "Termos de uso" com ícone de link externo (T3), banner "Seguro incluso para todas as locações" (T7). A1 explica cada recurso de acessibilidade antes de pedir a escolha.

**Lacuna:** não há ajuda contextual para o motivo dos documentos em T16 e N3.

## 4. Análise tela a tela

Cada tela é avaliada em usabilidade (heurísticas H1–H10 da seção 3), comunicabilidade (signos que explicam a interface) e coerência/acessibilidade.

### Entrada

#### T1 – Boas-vindas

- **Usabilidade:** duas ações claras e hierarquizadas, "Criar conta" (laranja, principal) e "Fazer login" (claro, secundário) — H8, H7.
- **Comunicabilidade:** a frase "Alugue e anuncie o que precisar!" e o logo (pin de mapa) dizem o propósito e o caráter local.
- **Acessibilidade:** "Criar conta" tem texto branco sobre laranja, 1,8:1 (falha AA); "Fazer login" tem 5,8:1.

#### T2 – Login

- **Usabilidade:** só 2 campos, "Lembrar-me", "Recuperar senha" e "Criar conta" como saídas — H3, H7, H8.
- **Comunicabilidade:** cartão translúcido agrupa o formulário; links sublinhados indicam navegação.
- **Acessibilidade:** rótulos verdes sobre o cartão têm ≈ 2,7:1 e o texto do botão Entrar 1,8:1; links claros sobre fundo escuro têm 9,3:1; os dois links ficam a ≈ 25 px um do outro, perto demais.

### Cadastro

#### T3 – Criar conta (1/3)

- **Usabilidade:** stepper mostra o tamanho do processo; termos com aceite explícito — H1, H5, H10.
- **Comunicabilidade:** ícone de link externo ao lado de "Termos de uso" avisa que abre fora da tela.
- **Acessibilidade:** checkbox de ≈ 21×19 px, abaixo de 24 px (WCAG 2.5.8); texto verde sobre painel cinza ≈ 4,5:1, no limite. O campo "Contato" não diz o tipo de contato.

#### T4 – Confirmar contato (2/3)

- **Usabilidade:** o texto mostra para onde o código foi enviado; "Reenviar código" e "Alterar telefone" resolvem os erros mais comuns — H1, H3, H6, H9.
- **Comunicabilidade:** 5 caixas separadas sugerem um código curto de dígitos.
- **Acessibilidade:** caixas grandes (≈ 58 px), fáceis de tocar; links de texto com ≈ 20 px de altura são pequenos.

#### T5 – Definir senha (3/3)

- **Usabilidade:** regras (8 caracteres, 1 maiúscula, 1 número) antes da digitação; confirmação de senha — H5, H6.
- **Comunicabilidade:** lista com marcadores explica o formato esperado; todos os 3 passos do stepper ficam preenchidos.
- **Acessibilidade:** sem ícone de mostrar/ocultar senha; as regras não mudam de estado quando cumpridas.

#### T6 – Conta criada!

- **Usabilidade:** confirma o resultado e oferece uma única próxima ação, "Entrar" — H1, H8.
- **Comunicabilidade:** check grande + texto + gradiente de marca formam um signo de sucesso redundante.
- **Acessibilidade:** "Entrar" tem o mesmo problema de contraste (1,8:1); a mensagem não depende só de cor.

### Home

#### T7 e T12 – Home

- **Usabilidade:** busca no topo, 5 categorias, mais alugados com preço e nota, "Como funciona?" — H6, H7, H8, H10.
- **Comunicabilidade:** banner "Seguro incluso para todas as locações" tranquiliza; carrossel cortado na borda indica rolagem horizontal.
- **Acessibilidade:** texto verde profundo sobre off-white tem 11,4:1; ícones laranja de "Como funciona?" têm 1,6:1 (decorativos, com rótulo); rótulos de categoria e notas são pequenos (≈ 10 px); "Olá, Usuário!" é genérico, e não há botão Aa nesta tela.

### Recuperação de senha

#### T8 – Informar telefone

- **Usabilidade:** um único campo e uma ação, com o motivo explicado ("para receber o código de validação") — H8, H10.
- **Comunicabilidade:** subtítulo "Identificar minha conta" nomeia a etapa.
- **Acessibilidade:** texto verde sobre cinza ≈ 4,5:1; ao contrário de T9 e T10, não há "Voltar ao início".

#### T9 – Código de verificação

- **Usabilidade:** repete o padrão de T4, o que reduz o aprendizado — H4, H3.
- **Comunicabilidade:** texto "Enviamos um código ... Digite-o abaixo" descreve o que ocorreu e o que fazer.
- **Acessibilidade:** mesmas observações de T4.

#### T10 – Nova senha

- **Usabilidade:** regras de senha idênticas às de T5; botão com o verbo da ação, "Redefinir senha" — H4, H5, H2.
- **Comunicabilidade:** o título "Recuperar senha" se mantém, mantendo o contexto.
- **Acessibilidade:** sem mostrar/ocultar senha.

#### T11 – Senha redefinida!

- **Usabilidade:** confirma e leva para "Entrar" — H1.
- **Comunicabilidade:** mesmo signo de sucesso de T6.
- **Acessibilidade:** botão laranja com 1,8:1.

### Aluguel

#### T13 – Busca

- **Usabilidade:** categorias, filtros recolhíveis e botão Buscar — H7, H8. Lacuna: tela vazia, sem buscas recentes ou populares (H6), e o campo no topo duplica o botão Buscar.
- **Comunicabilidade:** o ícone "…" de "Outros" indica mais categorias; a seta no "Filtros" mostra que expande.
- **Acessibilidade:** texto no campo de busca ≈ 4,6:1; blocos de categoria de ≈ 68×58 px.

#### T14 – Resultados

- **Usabilidade:** "12 resultados", foto, preço e nota em cada card; coração de favoritar — H1, H6, H7. Lacuna: títulos truncados, dois iguais ("Martelete Pr...").
- **Comunicabilidade:** coração vazio = não favoritado; "/dia" informa a unidade do preço.
- **Acessibilidade:** cards de 305×92 px; coração de ≈ 20 px, pequeno; fotos precisam de texto alternativo.

#### T15 – Detalhe do produto

- **Usabilidade:** galeria com 3 imagens, preço, regras de uso e disponibilidade antes de pedir — H1, H6, H10. Lacuna: o usuário não escolhe as datas.
- **Comunicabilidade:** ícone de calendário reforça "Disponibilidade"; pontos indicam a imagem atual.
- **Acessibilidade:** texto de regras com ≈ 11 px, pequeno para ler; botão principal com 12,8:1.

#### T16 – Confirme sua identidade

- **Usabilidade:** 3 itens listados juntos (RG/CNH, reconhecimento facial, comprovante) — H6, H8. Lacuna: nenhum item mostra se já foi enviado (H1) e não há explicação do motivo (H10).
- **Comunicabilidade:** ícones de câmera, rosto e documento reforçam cada rótulo.
- **Acessibilidade:** cards de ≈ 305×54 px, bom alvo de toque; contraste 9,7:1.

#### T17 – Aluguel solicitado!

- **Usabilidade:** confirma e resume período, produto e total (R$ 300,00 = 6 dias × R$ 50,00) — H1, H6. Lacuna: não há como acompanhar ou cancelar o pedido.
- **Comunicabilidade:** borda tracejada sugere um comprovante; "enviado para o locador" explica o próximo passo.
- **Acessibilidade:** subtítulo claro sobre verde com 5,4:1; botão laranja com 1,8:1.

### Acessibilidade do app

#### A1 – Acessibilidade

- **Usabilidade:** pergunta direta "Quer adaptar a tela para você?", lista dos recursos e duas saídas, "Adaptar a tela" (principal) e "Manter padrão" (contorno) — H3, H8, H10.
- **Comunicabilidade:** o círculo "Aa" nomeia o tema e reaparece em A4.
- **Acessibilidade:** texto verde rio sobre off-white com 5,9:1.

#### A2 – Recursos de apoio

- **Usabilidade:** três opções em cartões com caixa de seleção (alto contraste, texto ampliado, leitura por voz) e "Aplicar recursos" — H6, H7.
- **Comunicabilidade:** "Selecione um ou mais:" explica que a escolha é múltipla.
- **Acessibilidade:** caixa de ≈ 25 pt, acima de 24 px (WCAG 2.5.8) mas abaixo de 44 pt; o cartão inteiro deve ser área de toque.

#### A3 – Prévia

- **Usabilidade:** mostra "Exemplo de texto" com os recursos, lista os "Recursos ativos" e permite "Aprovar e continuar" ou "Alterar recursos" — H1, H3, H5.
- **Comunicabilidade:** o ícone de play no botão Ouvir indica áudio.
- **Acessibilidade:** Ouvir tem texto verde profundo sobre amarelo, 6,8:1, como a paleta prescreve.

#### A4 – Equipamentos (botão Aa)

- **Usabilidade:** o Aa no cabeçalho reabre as adaptações a qualquer momento — H7, H3. Lacuna: sem menu inferior, e os cards não têm nota nem favorito (T14 tem).
- **Comunicabilidade:** botão redondo claro destaca-se do cabeçalho escuro.
- **Acessibilidade:** Aa de ≈ 42 pt, com 11,4:1.

### Erros na recuperação de senha

#### E1 – Erro de telefone

- **Usabilidade:** banner no topo "Telefone não cadastrado ou falha no envio." e exemplo "(92) 99999-9999" no campo — H9, H5. Lacuna: duas causas na mesma frase.
- **Comunicabilidade:** ícone de triângulo de alerta reforça o texto; o banner é cinza, não vermelho, e o campo não muda.
- **Acessibilidade:** texto do banner 6,5:1; exemplo do campo ≈ 3,3:1, abaixo de 4,5:1.

#### E2 – Erro de código

- **Usabilidade:** "Código incorreto ou expirado." com "Reenviar código" e "Alterar telefone" logo abaixo do botão — H9, H3.
- **Comunicabilidade:** mesmo banner de E1, o que mantém o padrão de erro.
- **Acessibilidade/coerência:** 4 caixas de código (T9 tem 5) e título "Confirmar contato" dentro do fluxo "Recuperar senha".

#### E3 – Erro de senha

- **Usabilidade:** as regras da senha ficam acima dos campos, junto do aviso "As senhas não são iguais ou fogem das regras." — H5, H9. Lacuna: não diz qual das duas falhou.
- **Comunicabilidade:** lista curta ("Min. 8 caracteres", "1 letra maiúscula", "1 número") com texto diferente de T10.
- **Acessibilidade:** texto verde rio sobre o painel cinza com ≈ 4,5:1, no limite.

### Anunciar equipamento

#### N1 – Meu equipamento

- **Usabilidade:** formulário com rótulos numerados de 1 a 4 (categoria, fotos, título e descrição, estado) — H6, H8, H5.
- **Comunicabilidade:** botões "Câmera" e "Arquivo" com ícone; setas nos campos de seleção indicam lista.
- **Acessibilidade:** rótulos 5,9:1, mas textos de exemplo ("Selecione", "Título") com ≈ 3,2–3,9:1.

#### N2 – Preços e regras

- **Usabilidade:** 4 campos com exemplos ("R$ 0,00", "Nº de dias", "Ex: bairro") — H5, H6. Lacuna: "caução" e "prazo máximo" sem ajuda.
- **Comunicabilidade:** rótulo acima do campo, no mesmo padrão de T3.
- **Acessibilidade:** exemplos com ≈ 3,2:1, abaixo de 4,5:1.

#### N3 – Confirme sua identidade

- **Usabilidade:** reaproveita T16 com os mesmos três itens — H4. Pela decisão de projeto, só aparece no primeiro anúncio.
- **Comunicabilidade:** ícones de câmera, rosto e documento, iguais aos de T16.
- **Acessibilidade:** mesmas medidas de T16.

#### N4 – Documentos em análise

- **Usabilidade:** lista "Situação dos documentos" com selos "em análise" — H1. Lacuna: sem prazo nem próxima ação, e só há a seta de voltar.
- **Comunicabilidade:** o círculo com "…" indica espera e se diferencia do check de sucesso; rótulos "Documento, Selfie, Comprovante" diferem de N3.
- **Acessibilidade:** selos com texto verde profundo sobre amarelo (6,8:1); "Situação dos documentos" ≈ 4,7:1.

#### N5 – Revisar anúncio

- **Usabilidade:** resumo com foto e "Confirmar e ativar" ou "Alterar informações" — H3, H5, H6. Lacunas: "Retirada: 02/12/2026" mostra uma data, mas N2 pede o local; "R$: 50,00" com dois-pontos extra; "Fotos: 1/5" ambíguo; faltam título, descrição, estado, prazo e caução.
- **Comunicabilidade:** card verde-névoa com rótulos em negrito, no mesmo padrão dos cards do app.
- **Acessibilidade:** texto verde profundo sobre verde-névoa com ≈ 10:1.

#### N6 – Anúncio ativo

- **Usabilidade:** confirma que o anúncio está visível e mostra o card publicado — H1. Lacuna: o card diz "Diária" sem o valor.
- **Comunicabilidade:** check grande, texto "Seu anúncio já está visível para os locatários." e gradiente de marca, como T6, T11 e T17.
- **Acessibilidade:** "Concluir" com texto branco sobre amarelo, 1,8:1; subtítulo ≈ 4,0:1.

## 5. Comunicabilidade e signos metalinguísticos

Na Engenharia Semiótica, signos metalinguísticos explicam a própria interface: instruções, avisos, feedbacks e ícones que reforçam rótulos. A mensagem do designer, resumida: "você quer alugar ou anunciar equipamentos com segurança; por isso peço poucos dados por vez, confirmo cada passo e verifico sua identidade antes do aluguel".

### 5.1 Signos identificados

| Signo | Telas | O que comunica |
|---|---|---|
| Stepper 1-2-3 | T3–T5 | Posição e tamanho do cadastro |
| Check grande em círculo + título + gradiente de marca | T6, T11, T17 | Sucesso, com ícone, texto e cor juntos |
| Texto "Enviamos um código ... (92) 99999-9999" | T4, T9 | O que o sistema fez e para onde |
| "Reenviar código" e "Alterar telefone" | T4, T9 | Caminhos de recuperação antes do erro |
| Lista "A senha deve ter:" | T5, T10 | Regra explicada antes da ação |
| Ícone de link externo junto de "Termos de uso" | T3 | O link abre fora do app |
| Links sublinhados | T2–T5, T9, T10 | O que é clicável e não é botão |
| Seta de voltar | T4, T5, T8–T10, T13–T17 | Saída para a tela anterior |
| Banner "Alugue com segurança! Seguro incluso" | T7, T12 | Garantia e confiança |
| "Como funciona?" com lupa, calendário e caixa | T7, T12 | Os 3 passos do aluguel |
| Carrossel cortado na borda e "Ver todos" | T7, T12 | Há mais itens além dos visíveis |
| "12 resultados" | T14 | Resposta à busca feita |
| Estrela + nota + número de avaliações | T7, T12, T14, T15 | Prova social e qualidade |
| Coração vazio | T14, T15 | Ação de favoritar e estado atual |
| Pontos do carrossel | T15 | Imagem atual entre 3 |
| Ícone de calendário + "Disponível para 25/11 – 30/11" | T15 | Período de disponibilidade |
| Ícones de câmera, rosto e documento nos itens | T16 | Reforçam o rótulo e o tipo de envio |
| Círculo claro em volta do ícone ativo | T7, T12–T15 | "Você está aqui" |
| Card de borda tracejada "Detalhes do pedido" | T17 | Comprovante do pedido |

Cores que comunicam estado: verde-escuro marca a ação principal e o que está ativo; laranja chama a atenção para a primeira ação ou categoria; verde-claro agrupa conteúdo; gradiente com check indica conclusão. O erro (E1–E3) usa ícone de alerta e texto, mas o banner é cinza neutro, então a cor não comunica falha. A paleta prevê o vermelho `#B3261E`, ainda não aplicado.

### 5.2 Signos das telas adicionais

- Triângulo de alerta no banner (E1–E3): indica que a mensagem é um problema.
- Círculo "Aa" (A1, A4): nomeia o recurso de acessibilidade e leva a ele.
- Botão Ouvir com ícone de play (A3): mostra que o texto será lido em voz alta.
- Cartões com caixa de seleção e "Selecione um ou mais:" (A2): explicam a escolha múltipla.
- Selos amarelos "em análise" e círculo com "…" (N4): estado de espera, diferente do check de sucesso.
- Rótulos numerados 1–4 e ícones de câmera e arquivo (N1): ordem e tipo de envio.
- Exemplos nos campos ("(92) 99999-9999", "Ex: bairro"): mostram o formato esperado, com pouco contraste.

## 6. Acessibilidade

Contraste medido nas imagens (WCAG 1.4.3: texto ≥ 4,5:1; componentes gráficos ≥ 3:1):

### 6.1 Contraste

| Elemento | Telas | Razão | Resultado |
|---|---|:---:|---|
| Texto branco no botão amarelo `#F2B84B` | T1, T2, T6, T11, T17, N6 | 1,8:1 | Falha |
| Rótulos verde rio `#1F6B5C` sobre o cartão translúcido do login | T2 | ≈ 2,7:1 | Falha |
| Texto verde rio `#1F6B5C` sobre o painel cinza `#D9D9D9` | T3–T5, T8–T10 | ≈ 4,5:1 | No limite |
| Ícones laranja de "Como funciona?" sobre off-white | T7, T12 | 1,6:1 | Falha (decorativos, com rótulo) |
| Texto verde profundo `#123B3A` sobre off-white `#F6F7F2` | T7, T12–T16 | 11,4:1 | Passa |
| Botão verde-escuro com texto branco | T3–T5, T8–T10, T15, T16 | 12,8:1 | Passa |
| Texto sobre o campo de busca verde-claro | T7, T13 | 4,6:1 | Passa |
| Ícones inativos da barra inferior | T7, T12–T15 | 4,0:1 | Passa (≥ 3:1) |
| Texto claro sobre verde (tagline, subtítulo de T17) | T1, T17 | 5,4–7,0:1 | Passa |

Correção simples: aplicar nos botões amarelos o texto verde profundo `#123B3A` (6,85:1), como a própria paleta prescreve; trocar o painel cinza por off-white ou verde névoa; e usar fundo mais claro no cartão do login.

### 6.2 Telas adicionais

Medidas nos quadros do Figma; valores aproximados:

- **Passa:** texto do banner de erro `#123B3A` sobre `#BDBDBD` (6,5:1); Ouvir e selos "em análise" (6,8:1); texto de A2 sobre off-white (11,4:1); "Situação dos documentos" (4,7:1).
- **Falha:** "Concluir" em N6, branco sobre amarelo (1,8:1); exemplos nos campos de E1, N1 e N2 (≈ 3,2–3,9:1); subtítulo de N6 sobre o gradiente (≈ 4,0:1).
- **Alvos:** Aa ≈ 42 pt e banner de erro ≈ 60 pt de altura (bons); caixas de A2 ≈ 25 pt (acima de 24 px, abaixo de 44 pt).

### 6.3 Tamanho de toque

- **Bom:** botões principais de 262×42–43 px (próximo de 44 pt), cards de 305×92 px, blocos de categoria de 68×58 px, caixas do código de ≈ 58 px.
- **Pequeno:** checkbox de 21×19 px (T3) e "Lembrar-me" (T2); links de texto de ≈ 20 px de altura ("Recuperar senha", "Criar conta", "Reenviar código", "Alterar telefone"); coração (≈ 20 px, T14) e seta de voltar (≈ 24 px). Recomenda-se área de toque de 44×44 pt mesmo com ícone menor.

### 6.4 Tamanho de texto

Tamanho estimado: rótulos de categoria, notas "(120)" e o texto de regras de uso em T15 ficam em ≈ 10–12 px, abaixo do conforto de leitura; o resto usa 14–32 px.

### 6.5 Cor não é o único sinal

Sucesso usa check + texto; o item ativo da navegação usa círculo + cor; o stepper usa números; links usam sublinhado. O erro (E1–E3) usa ícone + texto, mas o banner é cinza neutro.

### 6.6 Texto alternativo e leitores de tela

A implementar:

- Fotos de produto (T7, T12, T14, T15): descrição curta, por exemplo "Martelete SDS azul com maleta, brocas e duas baterias".
- Ícones que agem (coração, seta, ícones da barra): rótulo de ação, como "Favoritar Martelete SDS", "Voltar", "Anunciar"; ícones decorativos (check de sucesso ao lado do texto, ícones de "Como funciona?") ficam ocultos para leitores de tela.
- Barra inferior com ícones e rótulos de texto visíveis; o "+" não é autoexplicativo.
- Campo do código com preenchimento automático de SMS; teclado numérico para telefone e código; mostrar/ocultar senha; ordem de foco seguindo a leitura; suporte a texto ampliado do sistema.

## 7. Problemas encontrados e recomendações

Severidade pela escala de Nielsen: 1 cosmético, 2 pequeno, 3 grande, 4 catastrófico.

### 7.1 Problemas das telas principais

| Local | Problema | Heurística | Sev. | Recomendação |
|---|---|---|:---:|---|
| T1, T2, T6, T11, T17, N6 | Texto branco sobre botão laranja (1,8:1) | H8, WCAG 1.4.3 | 3 | Texto verde profundo `#123B3A` sobre o amarelo (6,85:1), regra já prevista na paleta |
| T2 | Rótulos verdes sobre cartão translúcido (≈ 2,7:1) | H8, WCAG 1.4.3 | 3 | Rótulos escuros ou cartão mais claro |
| Todas | Erros só em E1–E3 (banner cinza, duas causas por mensagem); sem erro em login, cadastro e busca; sem loading | H1, H5, H9 | 3 | Erro em `#B3261E` com ícone, uma causa por mensagem e campo destacado; spinner nos envios |
| T15, T17 | O usuário não escolhe datas nem vê o cálculo do total antes de enviar | H3, H5 | 3 | Seletor de datas e resumo (dias × diária) antes de "Solicitar aluguel" |
| T14 | Títulos truncados e repetidos ("Martelete Pr...") | H6, H8 | 3 | Título em 2 linhas e marca ou potência no card |
| T16 | Itens sem status de envio; sem explicar o motivo; a identidade pode ser pedida de novo | H1, H7, H10 | 2 | Status por item (pendente/enviado), texto de motivo e reaproveitar verificação |
| T17 | Seta de voltar após enviar; sem cancelar nem acompanhar o pedido | H3 | 2 | Trocar a seta por "Ver meus pedidos" e oferecer "Cancelar solicitação" |
| T7, T12–T15 | Barra inferior só com ícones; "+" ambíguo | H2, H6 | 2 | Rótulos curtos: Início, Buscar, Anunciar, Favoritos, Perfil |
| T3, T2 | Checkbox de ≈ 21 px e links de ≈ 20 px | WCAG 2.5.8 | 2 | Área de toque de 44 pt |
| T3 | "Contato" difere de "Telefone" (T2, T8) | H2, H4 | 2 | Usar "Telefone" com máscara (DDD) |
| T13 | Tela vazia, sem buscas recentes; campo e botão Buscar duplicados | H6, H8 | 2 | Buscas recentes e populares; filtros por data, preço e distância |
| T5, T10 | Sem mostrar/ocultar senha; regras não indicam as já cumpridas | H5, H1 | 2 | Ícone de olho e check por regra cumprida |
| T3–T5, T8–T10 | Painel cinza `#D9D9D9` fora da paleta, contraste no limite | H4 | 1 | Usar off-white `#F6F7F2` como nas outras telas |
| T4, T5 | Passo concluído e passo atual têm o mesmo estilo no stepper | H1 | 1 | Check nos concluídos |
| T7, T14, T15, T17 | Estrela preenchida/vazia e "Voltar pro/ao início" | H4 | 1 | Padronizar ícone e texto |
| T7 e T12 | Mesma Home com espaçamentos diferentes | H4 | 1 | Manter uma única versão |

### 7.2 Problemas das telas adicionais

| Local | Problema | Heurística | Sev. | Recomendação |
|---|---|---|:---:|---|
| N5 | "Retirada: 02/12/2026" mostra data, mas N2 pede o local; "R$:" com dois-pontos; revisão sem título, estado, prazo e caução | H2, H4, H6 | 3 | Mostrar o local e todos os campos preenchidos |
| E1–E3 | Banner cinza `#BDBDBD` em vez do vermelho `#B3261E`; campo não destacado | H9 | 2 | Cor de erro da paleta e borda no campo |
| E1, E3 | Mensagem com duas causas, sem dizer como corrigir | H9 | 2 | Uma mensagem por causa, com a ação de correção |
| E2 | 4 caixas de código (T9 tem 5); títulos e rótulos diferentes do fluxo normal | H4 | 2 | Padronizar com T8–T10 |
| N1, N2, E1 | Exemplos nos campos com ≈ 3,2–3,9:1 | WCAG 1.4.3 | 2 | Escurecer para 4,5:1 ou mais |
| N4 | Sem prazo nem próxima ação; rótulos diferentes de N3 | H1, H4 | 2 | "Resposta em até X horas", botão "Voltar ao início", mesmos rótulos |
| N6 | "Concluir" com texto branco no amarelo (1,8:1); card com "Diária" sem valor | WCAG 1.4.3, H6 | 2 | Texto `#123B3A` e "R$ 50,00/dia" |
| A4, T7, T13 | Aa só em A4; A4 sem menu inferior e com busca e cards diferentes | H4, H7 | 2 | Aa nas telas internas e A4 no padrão de T13 e T14 |
| A2 | Caixas de ≈ 25 pt | WCAG 2.5.8 | 1 | Cartão inteiro clicável, com 44 pt |

### 7.3 Prioridade de correção

Prioridade de correção: contraste dos botões e rótulos, estados de erro/loading e seleção de datas, pois afetam todo o fluxo de login, cadastro e aluguel.

### 7.4 Cruzamento com a documentação do projeto

- **Contraste e estados de erro:** a paleta já resolve os dois problemas (verde profundo sobre amarelo, 6,85:1; erro em `#B3261E` com ícone e mensagem). O contraste ainda falha em T1, T2, T6, T11, T17 e N6, e o erro (E1–E3) usa banner cinza em vez do vermelho.
- **Tipografia:** os mínimos adotados (16 px de corpo, 14 px de rótulos) não são cumpridos em T7 e T12–T15 (≈ 10–12 px).
- **Escolha de período:** o mural (referências 9 e 11) previa calendário e resumo do pedido, ausentes em T15 e T17.
- **Botão Aa:** previsto no design final para a persona Raimunda (baixa visão), mas aparece só em A4, não em Home, Busca ou Resultados.
- **Menu inferior:** o sketch tinha rótulos; o design final ficou só com ícones.
- **Favoritos:** o dicionário de ícones prevê o coração preenchido para item favoritado, mas só o estado vazio aparece nas telas.
- **Identidade:** a decisão de projeto é pedir T16 só no primeiro aluguel; a tela é coerente, desde que não reapareça nos pedidos seguintes.
