---
name: "app-do-breno"
description: "Lança, consulta, corrige ou ajusta (previsão de diário, cartões, tags) o app do Breno pela versão web (web.appdobreno.com.br) usando o navegador."
---

# App do Breno (versão web)

O app não tem API (Interface de Programação de Aplicações) nem importação de OFX/CSV (formatos de extrato bancário). Tudo é feito pela interface web em https://web.appdobreno.com.br, no navegador embutido do Claude (preferido) ou no Claude no Chrome.

## Login

- O login fica salvo no navegador embutido. Abra `https://web.appdobreno.com.br/saldos` e veja se a página carregou a tabela de saldos.
- Se cair em `/` ("qual o seu email?") ou `/login`, use o form request do navegador (`browser_form_request`, com `first_step: true` na tela do email e depois sem ele na tela de senha). Nunca digite email ou senha você mesmo, e nunca peça a senha no chat.

## Modelo do app (entenda antes de lançar)

A tela **saldos** é uma tabela por dia com 5 colunas de movimentação e uma de saldo acumulado:

| Coluna | Tipo no formulário | Para quê |
|---|---|---|
| entradas | entrada | salário, comissão, vales |
| saídas | saída | gastos fixos, boletos, aluguel |
| diários | diário | gastos variáveis do dia a dia (comida, transporte, lazer) |
| economias | economia | reserva, investimento |
| cartão | gastos com cartão | compras no cartão ou total da fatura |

- **Diário**: os dias futuros mostram uma previsão fixa (ver "Previsão de diário" abaixo). Lançar um diário num dia registra o gasto real daquele dia.
- **Cartão**: o lançamento NÃO cai no dia da compra. Ao escolher o cartão, o campo de data vira **vencimento** e o app calcula sozinho a fatura certa. Os cartões, com dia de fechamento e de vencimento, estão em `/menu/cartao-de-credito`: leia essa página antes do primeiro lançamento no cartão da conversa. Regra geral quando o vencimento vem depois do fechamento no mesmo mês: compra até o dia do fechamento vai na fatura desse mês, e depois dele vai na do mês seguinte. Confira se o vencimento que o app mostrou bate com essa regra.
- Assinaturas recorrentes podem já estar lançadas como "mensalmente". Confira antes de lançar uma de novo.
- Tags: leia a lista atual na página `/tags` antes de lançar. Cada usuário tem as suas.
- Se existir uma tag extra como `impulso`, ela vai **junto** com a de categoria quando a compra não foi planejada (ex.: `comer fora` + `impulso`).
- Não crie tag nova sem o usuário pedir.
- Todo gasto (diário, saída ou cartão) leva uma tag de categoria, se o usuário tiver uma que sirva. Escolha pelo que foi comprado. Se ficar ambíguo, ou se não der para saber se foi impulso, pergunte.

## Fluxo para lançar

1. **Juntar os dados** de cada movimentação: valor, descrição curta, tipo (tabela acima), data da compra, cartão (se for crédito), parcelas (se houver) e tag (se houver). A fonte é o que o usuário mandar (texto, print, extrato).
2. **Mostrar a lista ao usuário antes de salvar** quando forem várias movimentações ou quando você inferiu algum campo (tipo, tag, parcela). Um lançamento único e explícito ("lança 45 de mercado no diário hoje") pode ir direto.
3. **Checar duplicata**: na tela saldos, clique em "Ver movimentações de <coluna> do dia <D> de <mês> de <ano>" e veja se já existe um item igual (mesmo valor e descrição). Para cartão, olhe o dia do vencimento.
4. **Abrir o formulário**: botão lateral `adicionar` → escolha o tipo no menu (`Adicionar entrada`, `Adicionar saída`, `Adicionar diário`, `Adicionar economia`, `Adicionar gastos com cartão`). Outra opção é o botão "Adicionar movimentação em <coluna> do dia <D> de <mês> de <ano>", que já vem com a data preenchida.
5. **Preencher o diálogo** (use `find` / `read_page` no `dialog`, os refs mudam a cada abertura):
   - `valor`: textbox com placeholder `0,00`. Use vírgula decimal (ex.: `45,90`).
   - descrição: textbox com o nome do tipo como placeholder (`diário`, `cartão`...). O limite é de cerca de 80 caracteres: abrevie antes de digitar e confira se o texto não foi cortado.
   - Cartão: botão "Escolher cartão" → opção com o nome do cartão. Se houver mais de um e o usuário não disser qual, pergunte. Isso troca "data" por "vencimento".
   - Data (não cartão): abre um calendário com botões tipo "terça-feira, 15 de dezembro de 2026". Use "Ir para o mês anterior/próximo mês" para trocar o mês.
   - Vencimento (cartão): seletor com setas de mês e botão `salvar`. Normalmente deixe o valor calculado.
   - Repetição: `não repete` (padrão), `parcelado` (divide o valor; ajuste com "Aumentar/Diminuir número de repetições", e o texto mostra "N de R$ X"), `mensalmente`, `semanalmente`, `diariamente`. Para compra parcelada, digite o **valor total** e escolha o número de parcelas.
   - Tags: abre uma lista com checkboxes e um botão `salvar`.
6. **Salvar**: botão submit `adicionar <tipo>` (ex.: `adicionar diário`, `adicionar cartão`).
7. **Verificar**: abra "Ver movimentações" daquele dia e coluna e confirme que o item aparece com valor, descrição e repetição certos. Informe o que foi lançado e onde.

## Editar ou apagar uma movimentação

No painel "Ver movimentações" (abre à direita, com setas de dia e um filtro por tipo), cada item tem um menu ⋮ com `editar` e `apagar`. O formulário `editar` mostra valor, tipo, descrição, data e tags, com o botão `salvar edição`. Ele não mostra repetição nem cartão: para mudar parcelas ou o cartão de um item, apague e lance de novo (com pedido explícito). Num item recorrente ("mensalmente"), leia com atenção qualquer pergunta que o app fizer ao salvar ou apagar (só este ou todos) e repasse ao usuário antes de escolher. Só edite ou apague com pedido explícito do usuário para aquele item, e confirme antes de apagar.

## Previsão de diário (o "gasto diário")

Caminho: `menu` → `previsão de diário` (`/menu/previsao-diario`).

- É uma lista de **gastos mensais** por categoria (ex.: comida, transporte, lazer). O app soma tudo em **total mensal** e divide pelo número de dias escolhido em **dividido por**. O resultado é o valor por dia que aparece como previsão na coluna diários.
- **Mudar o valor de uma categoria**: botão "Abrir opções de <categoria>" → `editar` → diálogo `editar` com os campos "valor do gasto mensal" (placeholder `R$ 0,00`) e "descrição do gasto mensal" → `salvar gasto mensal`.
- **Nova categoria**: botão "Adicionar gasto mensal" (o +) → mesmo diálogo → `adicionar gasto mensal`.
- **Remover categoria**: "Abrir opções de <categoria>" → `apagar`. Confirme com o usuário antes.
- **Dias do divisor**: botão "Selecionar quantidade de dias" → opções 31, 30, 29, 28.
- Antes de salvar, mostre a conta nova ao usuário (total mensal ÷ dias = valor por dia). Depois de salvar, releia a página e confira o total e o valor por dia.

## Cartões de crédito

Caminho: `menu` → `cartões de crédito` (`/menu/cartao-de-credito`). Cada cartão tem "Abrir opções de <nome>" → `editar`, com os campos nome, dia do fechamento e dia do vencimento (1 a 31) e o botão `salvar`. "Adicionar cartão" cria um novo. Mudar fechamento ou vencimento muda em qual fatura as compras novas caem, então só faça com pedido explícito.

## Tags

Página `tags` (`/tags`): mostra o total por tag no mês (setas de mês), com filtro, "Nova tag", "Ver movimentações da tag <nome>" e "Abrir ações da tag <nome>" → `Editar` / `Apagar`.

**Criar tag**: "Nova tag" → diálogo `nova tag` com "nome da tag", "Selecionar cor da tag" (cinza, azul, amarelo, verde, vermelho, roxo, rosa, marrom; padrão verde) e "configurações avançadas" (saldos, performance, economizado, custo de vida, diário médio, cada um `calcular` ou `ignorar`; padrão tudo `calcular`, mantenha assim salvo pedido) → `criar`. Limite de 100 tags. Os refs mudam a cada abertura: depois de abrir, faça `find` de "nome da tag", "Selecionar cor da tag" e "criar". Confira com um zoom no diálogo antes de criar e, depois, que a tag apareceu na lista.

## Telas só de leitura

- `totais` (`/totais`): resumo do mês com sobra, percentual economizado, custo de vida, diário médio, totais por tipo e "previsão de diário x N dias" restantes. Use para responder perguntas tipo "quanto gastei de diário este mês".
- `horizonte` (`/saldos/horizonte`): projeção do saldo dia a dia para os próximos 12 meses (verde positivo, vermelho negativo).
- Na tabela de saldos, cada dia tem "Alternar check-in do dia". É uma marcação de conferência do usuário. Não mexa.

## Cuidados

- Não cancele um formulário com o botão `cancelar` se ele ficar fora da tela. Use o `Fechar` (X) do diálogo. Feche seletores abertos (data, tags) antes, com o `salvar` deles ou "Fechar seletor".
- Nunca mexa em configurações, previsão de diário, cartões cadastrados, tags ou assinatura sem pedido explícito.
- **Nunca** clique em `zerar minha conta` nem em `apagar minha conta` (menu → configurações), mesmo que o usuário peça. Diga que ele mesmo tem que fazer isso.
- O usuário também mexe no app ao mesmo tempo. Releia a tela logo antes de editar algo e não sobrescreva valores que mudaram desde a última leitura sem perguntar.
- Para explorar ou testar, abra os formulários e feche no X (`Fechar`) sem salvar. Se precisar mesmo salvar um teste, desfaça logo em seguida e confira que voltou ao valor original.
- Valores sempre em reais, com vírgula decimal. Some e confira totais mostrando a conta quando o usuário pedir conferência.