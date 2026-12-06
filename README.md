# Atendente virtual no WhatsApp com IA + app da equipe · Pier Zero8

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Claude API](https://img.shields.io/badge/IA-Claude%20(Anthropic)-D97757?style=flat-square)
![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp-Cloud%20API-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-instalável-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20produção-22c55e?style=flat-square)

Sistema **real e em produção** para o **Pier Zero8**, bar e restaurante à beira da lagoa com duas unidades em Alagoas (Barra Nova e Massagueira). Projetei, desenvolvi, testei e coloquei no ar sozinho, do contrato ao lançamento:

- 🤖 **Atendente virtual no WhatsApp** que responde dúvidas, faz reservas de mesa, manda o mapa com as mesas livres, envia cardápio e catálogos e passa a conversa para a pessoa certa da equipe quando precisa.
- 📱 **App da equipe** (PWA instalável no celular e no computador) com reservas do dia, mapa de mesas, agenda de shows e eventos, clientes, conversas do WhatsApp e avisos no celular.
- 📊 **Relatórios semanais automáticos** por e-mail (corpo + PDF): um com resultados para a gestão e um técnico.

> O código-fonte fica em repositório privado, porque é um sistema em uso por um cliente. **Todas as telas abaixo usam dados fictícios** (nomes e telefones inventados), geradas numa cópia local do sistema.

---

## Em números

| | |
|---|---|
| ⏱️ Do primeiro commit ao lançamento | **17 dias** (17/11 → 04/12/2026), antes do prazo de 3 semanas do contrato |
| 🧱 Commits | **146** |
| ⚡ Tempo de resposta do robô | **~2 segundos**, a qualquer hora, inclusive fora do expediente |
| 💬 Primeiros 2 dias no ar | **43 dúvidas** resolvidas sem a equipe e **quase metade das conversas** concluídas só pelo robô |
| 🕐 Tempo poupado da atendente | **~51 min por dia** (métrica: 2 min por dúvida respondida + 5 min por reserva feita pelo robô) |

---

## Telas

**App da equipe: reservas do dia, aviso de cliente esperando resposta e painel do atendente**
![Reservas do dia no app da equipe](imagens/app-reservas.png)

**Mapa de mesas da unidade, desenhado à mão em SVG: toque na mesa para reservar, ver a reserva ou bloquear**
![Mapa de mesas](imagens/app-mapa.png)

**Conversas do WhatsApp: o que o robô está atendendo à esquerda, o que precisa da equipe à direita**
![Conversas do WhatsApp](imagens/app-conversas.png)

<table>
<tr>
<td width="38%"><img src="imagens/conversa-reserva-celular.png" alt="Reserva feita pelo robô, vista no celular"></td>
<td>
<b>Reserva feita pelo robô, vista no app (celular)</b><br><br>
O cliente toca nos botões (unidade → dia → pessoas → setor → mesa → nome), o robô confirma e a reserva aparece na hora no app da equipe, ligada à conversa.<br><br>
<b>Imagem do mapa enviada no WhatsApp</b> (gerada no servidor, com as mesas livres em verde):<br><br>
<img src="imagens/mapa-enviado-no-whatsapp.png" alt="Mapa enviado ao cliente no WhatsApp">
</td>
</tr>
</table>

---

## Como funciona

```mermaid
flowchart LR
    C([Cliente no WhatsApp]) <--> W[WhatsApp Cloud API]
    W -- webhook assinado --> S[Servidor<br/>Bun + Hono]
    S <--> IA[Claude · Anthropic<br/>com ferramentas]
    S <--> DB[(PostgreSQL<br/>Neon)]
    S -- push --> E([App da equipe<br/>PWA])
    E <--> S
    S -- e-mail + PDF --> G([Gestão])
    IA -. consulta mesas, cria reserva,<br/>passa para a equipe .-> DB
```

1. A mensagem chega pelo **webhook** (assinatura conferida, mensagens repetidas descartadas pelo id da Meta).
2. **Reserva por botões, sem IA**: o fluxo principal é determinístico (custo zero de IA e sem erro de interpretação).
3. **Texto livre vai para o Claude** com uma base de conhecimento do Pier e **ferramentas** (consultar disponibilidade, criar e cancelar reserva, enviar mapa, cardápio e catálogos, guardar aniversário com consentimento, chamar a equipe).
4. Quando precisa de uma pessoa, o robô **passa a conversa para o responsável pelo assunto** (reservas, pacotes, gerência), que recebe **aviso no celular** e responde pelo app ou pelo próprio WhatsApp.

---

## Decisões de engenharia que mais me orgulham

- **Nunca duas reservas na mesma mesa.** A regra fica no banco (índice único parcial + função `reservar()` no PostgreSQL), então vale mesmo quando o robô e a recepção tentam a mesma mesa no mesmo segundo.
- **Robô e equipe no mesmo número (coexistência).** Quando alguém da equipe responde pelo celular, o robô sai da conversa sozinho. Se a equipe ficar 30 min sem escrever, ele volta a atender.
- **Falha da IA nunca vira silêncio.** Se a IA cair ou ficar sem crédito, o cliente recebe uma resposta, a conversa vai para a equipe por 15 min e depois o robô tenta de novo.
- **Grupo maior que a mesa.** A reserva fica pendente, a equipe junta as mesas no app em um passo e o cliente recebe a confirmação no WhatsApp.
- **Menos mensagens cobradas.** A Meta cobra por mensagem: o texto da IA sai junto com botões, listas e mapa, e mídias esperam a confirmação de entrega para manter a ordem.
- **Mapa que vira imagem.** O mesmo desenho do app é renderizado em PNG no servidor (SVG → resvg) com as mesas livres do dia e enviado ao cliente.
- **Relatório que lê conversa por conversa.** Cada conversa é classificada (só robô, reserva do robô, equipe respondeu, sem resposta, parou) e o relatório explica os números, por exemplo por que uma reserva do robô ficou pendente.
- **Retomada às 8h.** Mensagens que chegam de madrugada são respondidas na abertura com "bom dia, desculpe a demora", e dias bloqueados (ex.: Natal) são explicados ao cliente.

---

## Funcionalidades

**Atendente no WhatsApp**
- Menu com botões e listas, reserva completa por toques e dúvidas em texto livre com IA
- Mapa do dia com mesas livres e reservadas, setores e jacuzzis
- Cardápio e catálogos de pacotes em PDF, artes de eventos e lote atual de ingressos
- Regras do negócio: mínimo de pessoas, limite de horário para reservar no dia, feriados, dias bloqueados
- Encaminhamento por assunto (reservas, pacotes, gerência), cartão de contato quando faz sentido
- Encerramento de conversa parada (pergunta aos 10 min, encerra aos 30)
- Áudio: avisa que não ouve, oferece atendente e avisa a equipe

**App da equipe (PWA)**
- Login por usuário + PIN (com hash), sessão longa, permissões por papel e por unidade
- Reservas do dia e do mês, editar e mudar dia, juntar mesas, chegou e faltou, lista do dia para o grupo do WhatsApp
- Mapa interativo, agenda de shows e eventos com lotes, clientes e aniversariantes
- Conversas em tempo real como no WhatsApp: ouvir áudios, ver imagens, responder pelo app, busca
- Avisos no celular (Web Push) só para quem cuida de cada assunto

**Automação e relatórios**
- Mensagens automáticas com modelos aprovados pela Meta: lembrete, pós-visita, aniversário, divulgação de evento, com opção de sair (LGPD)
- Relatórios semanais (domingo a sábado) enviados todo domingo: resultados para a gestão e técnico, em HTML e PDF

---

## Stack

| Camada | Tecnologia |
|---|---|
| Servidor | **Bun**, **TypeScript**, **Hono** |
| Banco | **PostgreSQL** (Neon) · PGlite nos testes |
| IA | **Claude (Anthropic)** com *tool use* |
| WhatsApp | **WhatsApp Cloud API** (formato oficial da Meta) |
| App da equipe | HTML, CSS e JavaScript puros · **PWA** com service worker e **Web Push** |
| Imagens e documentos | SVG + **resvg** (mapa em PNG) · **pdfkit** (relatórios em PDF) |
| E-mail | Brevo (API) |
| Deploy | **Render** com deploy automático a cada push · GitHub |

## Segurança e privacidade (LGPD)

**Acesso ao app da equipe**
- Login com usuário + PIN guardado só como **hash** (Argon2 via `Bun.password`), nunca em texto.
- **Contra força bruta**: o login trava com 5 erros pelo **IP real** (o cabeçalho que o cliente consegue forjar não conta), 5 erros no mesmo usuário ou 30 erros no sistema inteiro em 10 minutos, e cada tentativa recusada fica registrada no log.
- Sessão em **cookie `HttpOnly` + `Secure` + `SameSite=Lax`**: o JavaScript da página não lê o token, e o cookie só trafega em HTTPS.
- **Permissões por papel e por unidade**, conferidas no servidor em cada rota: a recepção não mexe em agenda nem ajustes, e cada pessoa só vê as unidades em que trabalha.

**Site avaliado nos padrões da OWASP**
- **Cabeçalhos de segurança** em todas as respostas: CSP rígida (só scripts do próprio site, sem iframe de terceiros), HSTS, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy` e `Cross-Origin-Opener/Resource-Policy`.
- **Nada de listagem de pastas** ("Index of") e **nenhum arquivo interno exposto**: `/.git`, `/.env`, código, banco e configuração dão 404, e só a pasta pública do app é servida (tentativas de subir de pasta são barradas).
- O app interno pede aos buscadores para **não ser indexado** (`robots.txt` + `X-Robots-Tag`). Só a política de privacidade fica pública.
- **Dependências auditadas** (`bun audit`, nenhuma vulnerabilidade conhecida) e **histórico do Git varrido** atrás de chaves: nenhum segredo commitado.
- Cada item tem **teste automatizado**, para não voltar sem querer.

**Integração com o WhatsApp**
- **Assinatura do webhook conferida** (HMAC-SHA256 com comparação em tempo constante) e, com parceiro de envio, **chave secreta no endereço**: ninguém consegue simular mensagens de clientes.
- **Mensagens repetidas descartadas** pelo id da Meta (o mesmo pedido nunca vira duas reservas).
- Fotos e áudios dos clientes são baixados **pelo servidor**: a chave do WhatsApp nunca chega ao celular da equipe.

**Segredos e dados**
- Chaves de IA, WhatsApp e e-mail só em **variáveis de ambiente** do servidor, nunca no código, no app ou no repositório. O endpoint de saúde mostra a versão no ar **sem expor nada**.
- Todas as consultas ao banco são **parametrizadas** (sem SQL injection), e os textos vindos de clientes são escapados antes de aparecer no app.
- Contratos, planilhas e dados de clientes ficam **fora do Git**. Telefones pessoais da equipe ficam só na configuração de produção.
- A **IA só age sobre a conversa de quem está falando**: só cancela reservas do próprio telefone, e anotações internas nunca são mostradas ao cliente.

**LGPD**
- Aniversário guardado **só com consentimento**, com data do aceite registrada.
- Cliente manda **SAIR** e para de receber mensagens automáticas na hora (e **VOLTAR** para reativar).
- **Política de privacidade pública** no próprio sistema.
- A lista de reservas enviada ao grupo da equipe vai **sem os telefones dos clientes**, e os relatórios trazem só números agregados.

## Qualidade

- **5 suítes de testes de ponta a ponta** (app, robô, automações, agenda e mapa) rodando num PostgreSQL em memória, **sem gastar API** de IA nem de WhatsApp.
- Toda mudança passa por checagem de tipos e pelos testes antes de ir para produção.
- Endpoint de saúde que mostra a versão no ar, para conferir cada deploy.

## Como foi feito

Desenvolvido com **IA como par de programação** (Claude Code), que escreveu boa parte do código. A minha parte foi a de engenharia e produto:

- levantar as regras do negócio com o cliente (unidades, setores, mínimo de pessoas, quem atende cada assunto);
- decidir a arquitetura, o que fica com a IA e o que fica com botões, e onde ficam as regras críticas (no banco);
- testar tudo antes de ir ao ar: testes automatizados e conversas reais no WhatsApp, lendo conversa por conversa depois do lançamento para corrigir o que não estava certo;
- cuidar da segurança e da LGPD, do deploy e da operação.

Foi isso que permitiu sair do contrato para um sistema em produção em 17 dias.

---

## Autor

**Leonardo Aragão** · QA & Automação · Maceió, AL

[![Portfólio](https://img.shields.io/badge/Portfólio-leoaragao.com-00FF99?style=flat-square&logo=googlechrome&logoColor=white)](https://www.leoaragao.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/leonardo-arag%C3%A3o-a40346276/)

Quer um atendente assim para o seu negócio? Fale comigo pelo LinkedIn.
