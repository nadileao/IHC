# 🎬 Microinterações do App
 
**Documentação dos fluxos principais prototipados no Figma**
 
## 🔎 Visão geral
 
Este documento descreve as **microinterações** desenhadas e prototipadas no Figma para o aplicativo de **aluguel de ferramentas e equipamentos entre pessoas**.
 
Cada fluxo é demonstrado em **vídeo**, mostrando o comportamento real do protótipo (transições, estados, feedbacks visuais e respostas aos toques do usuário). Abaixo de cada vídeo há uma tabela explicando, etapa por etapa, o que acontece e por que aquela interação existe.
 
> **O que é uma microinteração?**
> É uma resposta visual ou de comportamento a uma ação do usuário (um toque, um envio, uma mudança de estado) que comunica o que está acontecendo no sistema e guia o próximo passo.
 
---
 
## 👥 Papéis de usuário
 
Dentro do app, a mesma conta pode assumir **dois papéis**, dependendo da intenção do usuário:
 
| Papel | Quem é | Objetivo principal |
|---|---|---|
| 🛠️ **Locador** | Quem **tem** um equipamento e quer disponibilizá-lo para aluguel | Anunciar com segurança e começar a gerar renda |
| 🔍 **Locatário** | Quem **precisa** de um equipamento por um período | Encontrar, solicitar o aluguel e retirar/receber o item |
 
---
 
## 🛠️ Fluxo do Locador
 
**Objetivo:** cadastrar um equipamento, verificar a identidade e ativar o anúncio.
 
### ▶️ Vídeo da interação
 
https://drive.google.com/file/d/1zNqTRVB5Ovwl0x-g2NWpaCRdea6GbVyx/view?usp=sharing
 
### 🗺️ Jornada em 7 etapas
 
```text
Home → Meu equipamento → Preços e regras → Confirme sua identidade
     → Documentos em análise → Revisar anúncio → Anúncio ativo
```
 
### 📋 Detalhamento das microinterações
 
<table>
  <thead>
    <tr>
      <th width="40">#</th>
      <th width="170">Tela</th>
      <th>Microinteração (gatilho → resposta)</th>
      <th width="260">Objetivo de UX</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td><b>Home</b></td>
      <td>
        Toque no botão <b>＋</b> da barra de navegação inferior → inicia o cadastro de um equipamento.<br>
        O ícone ativo da barra (<i>Home</i>) fica destacado para indicar a localização atual.
      </td>
      <td>Dar um ponto de entrada claro para o papel de locador sem tirar o usuário do contexto de navegação.</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td><b>Meu equipamento</b></td>
      <td>
        Seleção de <b>Categoria</b> e <b>Estado de conservação</b> em campos do tipo <i>dropdown</i>.<br>
        Botões <b>Câmera</b> e <b>Arquivo</b> para adicionar fotos.<br>
        Campos de <b>Título</b> e <b>Descrição</b> com <i>placeholder</i> que orienta o preenchimento.<br>
        Botão <b>Prosseguir</b> avança para a próxima etapa.
      </td>
      <td>Reduzir esforço de preenchimento com opções pré-definidas e oferecer dois caminhos para as fotos.</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td><b>Preços e regras</b></td>
      <td>
        Preenchimento de <b>Valor da diária</b>, <b>Prazo máximo de locação</b>, <b>Valor da caução</b> e <b>Bairro/local de retirada</b>.<br>
        Seta de voltar no cabeçalho permite corrigir a etapa anterior sem perder dados.
      </td>
      <td>Deixar claras as regras de negócio antes de publicar e permitir revisão a qualquer momento.</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td><b>Confirme sua identidade</b></td>
      <td>
        Três cartões de envio: <b>Foto do RG/CNH</b>, <b>Reconhecimento facial</b> e <b>Comprovante de residência</b>.<br>
        Cada cartão responde ao toque abrindo a captura/seleção do item correspondente.
      </td>
      <td>Transmitir segurança e transparência sobre o que é exigido, dividindo a verificação em passos pequenos.</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td><b>Documentos em análise</b></td>
      <td>
        Ícone de reticências em círculo indica processamento.<br>
        Lista <b>Situação dos documentos</b> com selos <code>em análise</code> (Documento, Selfie, Comprovante).<br>
        Link <b>Revisar anúncio</b> permite seguir sem esperar a aprovação.
      </td>
      <td>Comunicar o estado do sistema (feedback de espera) e evitar que o usuário fique "preso" na tela.</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td><b>Revisar anúncio</b></td>
      <td>
        Cartão-resumo com foto, <b>Categoria</b>, <b>Fotos</b>, <b>Preço (diária)</b> e <b>Retirada</b>.<br>
        Botão primário <b>Confirmar e ativar</b> e link secundário <b>Alterar informações</b>.
      </td>
      <td>Dar uma última checagem antes da publicação, com ação principal e ação de correção bem hierarquizadas.</td>
    </tr>
    <tr>
      <td align="center">7</td>
      <td><b>Anúncio ativo</b></td>
      <td>
        Ícone de <b>check</b> confirma o sucesso.<br>
        Mensagem "Seu anúncio já está visível para os locatários" e miniatura do item publicado.<br>
        Botão <b>Concluir</b> (em destaque amarelo) encerra o fluxo.
      </td>
      <td>Recompensar o usuário ao final da jornada e confirmar que a ação teve efeito.</td>
    </tr>
  </tbody>
</table>
 
---
 
## 🔍 Fluxo do Locatário
 
**Objetivo:** encontrar um equipamento, solicitar o aluguel e enviar ao locador o pedido, já com a identidade verificada.
 
### ▶️ Vídeo da interação
 
https://drive.google.com/file/d/1QlRaVpitD_RCiCWHfOHwM8L49iy5AV6Y/view?usp=sharing
 
### 🗺️ Jornada em 6 etapas
 
```text
Home → Busca → Resultados → Detalhes do equipamento
     → Confirme sua identidade → Aluguel solicitado
```
 
### 📋 Detalhamento das microinterações
 
<table>
  <thead>
    <tr>
      <th width="40">#</th>
      <th width="170">Tela</th>
      <th>Microinteração (gatilho → resposta)</th>
      <th width="260">Objetivo de UX</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td><b>Home</b></td>
      <td>
        Toque na <b>barra de busca</b> ("Buscar ferramentas, máquinas…") ou no ícone de lupa da barra inferior → abre a tela de busca.<br>
        Carrossel de <b>categorias</b> e de <b>Mais alugados</b> responde à rolagem horizontal; <b>Ver todos</b> amplia a lista.<br>
        Bloco <b>Como funciona?</b> resume o processo em 3 passos: Busque, Reserve, Retire ou receba.
      </td>
      <td>Oferecer vários caminhos de descoberta (busca, categoria, itens populares) a partir de uma única tela.</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td><b>Busca</b></td>
      <td>
        Campo <b>Buscar equipamentos</b> recebe o termo digitado.<br>
        <b>Categorias</b> (Ferramentas, Jardinagem, Construção, Outros) funcionam como atalhos de filtro.<br>
        Menu <b>Filtros</b> (dropdown) refina o resultado; botão <b>Buscar</b> executa a pesquisa.<br>
        Ícone de lupa fica destacado na barra inferior.
      </td>
      <td>Permitir que o usuário parta de uma palavra-chave ou de uma categoria, conforme o quão específica for sua necessidade.</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td><b>Resultados</b></td>
      <td>
        Contador <b>"12 resultados"</b> confirma a busca por "Martelete".<br>
        Cada cartão mostra foto, nome, preço por dia e avaliação; toque no cartão abre os detalhes.<br>
        Ícone de <b>coração</b> favorita o item sem sair da lista.
      </td>
      <td>Facilitar a comparação rápida entre opções e permitir salvar itens de interesse com um toque.</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td><b>Detalhes do equipamento</b></td>
      <td>
        Galeria de fotos com <b>indicador de páginas</b> (3 pontos) e navegação por deslize.<br>
        Coração no cabeçalho para favoritar.<br>
        Informações de nota, <b>preço por dia</b>, <b>descrição e regras de uso</b> e <b>disponibilidade</b> (ex.: 25/11 – 30/11).<br>
        Botão fixo <b>Solicitar aluguel</b> avança para a verificação.
      </td>
      <td>Reunir tudo o que o usuário precisa para decidir e manter a ação principal sempre visível na base.</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td><b>Confirme sua identidade</b></td>
      <td>
        Mesmos três cartões do fluxo do locador: <b>Foto do RG/CNH</b>, <b>Reconhecimento facial</b> e <b>Comprovante de residência</b>.<br>
        Cada cartão abre a captura/seleção do item; <b>Prosseguir</b> envia o pedido.
      </td>
      <td>Gerar confiança entre as duas pontas (locador e locatário) com um padrão de verificação reconhecível.</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td><b>Aluguel solicitado</b></td>
      <td>
        Ícone de <b>check</b> confirma o envio.<br>
        Mensagem "Seu pedido foi enviado para o locador".<br>
        Cartão <b>Detalhes do pedido</b> com <b>Período</b> (25/11 – 30/11), <b>Produto</b> (Martelete SDS) e <b>Total</b> (R$ 300,00).<br>
        Botão <b>Voltar pro início</b> (amarelo) encerra o fluxo.
      </td>
      <td>Confirmar que a solicitação foi registrada, resumir o que foi pedido e devolver o usuário a um ponto seguro do app.</td>
    </tr>
  </tbody>
</table>
 
 
---
 
## 🧩 Padrões de microinteração
 
Padrões que se repetem nos dois fluxos e garantem consistência:
 
| Padrão | Onde aparece | Comportamento |
|---|---|---|
| **Botão primário** | Prosseguir, Confirmar e ativar, Buscar, Solicitar aluguel | Verde-escuro de largura total, sempre na base da tela |
| **Botão de conclusão** | Concluir, Voltar pro início | Amarelo de destaque, usado apenas no fim do fluxo |
| **Tela de sucesso** | Anúncio ativo, Aluguel solicitado | Fundo em degradê verde com ícone de check e resumo do que foi feito |
| **Verificação de identidade** | Locador (etapa 4) e Locatário (etapa 5) | Mesma tela e mesmos 3 cartões de envio, nos dois papéis |
| **Navegação por seta** | Cabeçalho de cada etapa | Volta à tela anterior preservando os dados |
| **Barra de navegação** | Home, Busca, Resultados, Detalhes | Ícone ativo destacado (Home ou Busca), com ação central **＋** |
| **Favoritar** | Resultados, Detalhes | Ícone de coração alterna entre salvo e não salvo |
| **Selos de status** | Documentos em análise | Rótulo amarelo `em análise` que comunica o estado atual |
| **Links secundários** | Revisar anúncio, Alterar informações | Texto sublinhado para ações de menor prioridade |
| **Campos com placeholder** | Formulários e busca | Texto de apoio que orienta o preenchimento |
 
---
