# Skill do app do Breno para o Claude

Skill que ensina o Claude a usar a versão web do [app do Breno](https://web.appdobreno.com.br) pelo navegador. Você escreve "lança 45 de mercado no diário de hoje" e o Claude preenche o formulário, salva e confere.

> Projeto pessoal e **não oficial**, sem vínculo com o app do Breno, a Escola do Breno ou a Anthropic. Para usar, você precisa ter acesso ao app.

## O que ela faz

- Lança entradas, saídas, diários, economias e gastos no cartão, inclusive parcelados e recorrentes
- Confere se o lançamento já existe antes de salvar
- Edita ou apaga uma movimentação, só quando você pede
- Consulta totais do mês, tags e projeção de saldo
- Ajusta a previsão de diário, os cartões e as tags
- Adapta-se quando um botão ou campo do app muda, e registra a correção

O app não tem API (Interface de Programação de Aplicações), então tudo passa pela interface web.

## Requisitos

- Conta ativa no app do Breno
- Claude com suporte a skills
- Um navegador que o Claude controle: o embutido no app do Claude para computador ou a extensão Claude in Chrome

## Instalação

### No Claude (web ou computador)

1. Baixe este repositório em **Code → Download ZIP** e extraia.
2. Compacte só a pasta `skills/app-do-breno` em um `.zip`.
3. Nas configurações do Claude, abra a área de skills e envie esse `.zip`.
4. Ative a skill e comece uma conversa nova.

### No Claude Code

**Opção 1: plugin (recomendada)**

```
/plugin marketplace add CarvalhoJeo/skill-app-do-breno
/plugin install app-do-breno@skill-app-do-breno
```

Reinicie o Claude Code depois de instalar.

Para receber as correções sozinho, ative a atualização automática, que vem desligada: `/plugin` → aba **Marketplaces** → `skill-app-do-breno` → ative **auto-update**. Para atualizar na hora, escolha **Update marketplace** no mesmo menu.

**Opção 2: copiar a pasta**

```bash
git clone https://github.com/CarvalhoJeo/skill-app-do-breno.git
mkdir -p ~/.claude/skills
cp -r skill-app-do-breno/skills/app-do-breno ~/.claude/skills/
```

Use só uma das opções, senão a skill aparece duas vezes.

O Claude Code também precisa de acesso a um navegador, como a extensão Claude in Chrome.

## Primeiro uso

1. Peça: "abre o app do Breno".
2. Se aparecer a tela de login, entre você mesmo. **Não mande sua senha no chat.**
3. Teste sem gravar nada: "abre o formulário de diário e fecha sem salvar".

## Quando o app muda

A skill traz um mapa das telas, com a data da última conferência. Se algo estiver diferente, o Claude:

1. relê a tela e procura o equivalente pela função;
2. continua só se a troca for clara. Em campo novo obrigatório ou dúvida, para antes de salvar e pergunta;
3. confere o resultado e registra a correção. No Claude Code, ela fica em `~/.claude/app-do-breno/interface-local.md`, que não se perde nas atualizações;
4. oferece mandar a correção para este repositório, e só envia se você aprovar.

Correções aceitas aqui saem em uma versão nova. Quem ativou a atualização automática recebe sem fazer nada. Quem instalou por `.zip` ou copiando a pasta precisa instalar de novo.

A autoatualização só mexe na descrição da interface, nunca nas regras de segurança.

Achou uma mudança? [Abra uma issue](https://github.com/CarvalhoJeo/skill-app-do-breno/issues) com a tela, o que era e o que virou. Não inclua valores nem dados da sua conta.

## Exemplos

- "Lança 45,90 de mercado no diário de hoje"
- "Comprei um tênis de 400 em 4x no cartão"
- "Quanto gastei de diário este mês?"
- "Muda a previsão de comida para 600 por mês"

## Segurança

- A skill não guarda senha, cartão nem dados da sua conta. Cartões e tags são lidos do app na hora.
- Ela instrui o Claude a nunca clicar em "zerar minha conta" ou "apagar minha conta".
- São instruções para uma IA (Inteligência Artificial), que pode errar. Confira os lançamentos importantes.
