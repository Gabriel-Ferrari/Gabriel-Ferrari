<div align="center">

# Gabriel Ferrari Silva

**Engenheiro de Software Full Stack** · Angular · TypeScript · Python/FastAPI · AWS/GCP · Agentes de IA (LangGraph, LLMs)<br>
São Paulo · 7 anos construindo o CRM/ERP imobiliário da [Imobzi](https://imobzi.com)

<a href="https://www.linkedin.com/in/gabriel-ferrari-silva"><img src="https://skillicons.dev/icons?i=linkedin" height="32" alt="LinkedIn"></a>&nbsp;
<a href="mailto:ferrari.gabriel2002@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" height="32" alt="E-mail"></a>

<img src="https://skillicons.dev/icons?i=angular,ts,rxjs,tailwind,sass,react,python,fastapi,postgres,redis,elasticsearch,firebase,gcp,aws,docker,cloudflare,supabase,kotlin,vitest,jest,githubactions&perline=11" alt="Angular, TypeScript, RxJS, Tailwind, Sass, React, Python, FastAPI, Postgres, Redis, Elasticsearch, Firebase, Google Cloud, AWS, Docker, Cloudflare, Supabase, Kotlin, Vitest, Jest, GitHub Actions">

</div>

## Projetos

<table>
<tr>
<td colspan="2" valign="top">

<a href="https://d1tw96bgkufe71.cloudfront.net"><img src="https://raw.githubusercontent.com/Gabriel-Ferrari/copiloto-atendimento/main/docs/tela-atendimento.jpg" alt="Tela do copiloto de atendimento: a conversa com o rascunho da resposta e, ao lado, os passos que levaram a ela"></a>

### [copiloto-atendimento](https://github.com/Gabriel-Ferrari/copiloto-atendimento)

Copiloto de atendimento bancário com agentes em LangGraph. A triagem separa os assuntos da mensagem, especialistas de cartões, Pix e conta respondem em paralelo (consultando dados e normas com RAG em pgvector) e uma etapa final junta tudo numa resposta só. Ação sensível, como bloquear cartão ou pedir a devolução de um Pix, e a resposta final esperam a aprovação do atendente. Na AWS, com o modelo no Bedrock, especialistas em filas SQS atendidas por workers no ECS Fargate e infraestrutura em CDK; eval da triagem e LLM-as-judge.

`LangGraph` `Python` `FastAPI` `Angular 22` `Postgres/pgvector` `Amazon Bedrock` `SNS/SQS` `AWS CDK`

[Demo](https://d1tw96bgkufe71.cloudfront.net) · [Código](https://github.com/Gabriel-Ferrari/copiloto-atendimento)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://grana.ferrari-gabriel2002.workers.dev"><img src="https://raw.githubusercontent.com/Gabriel-Ferrari/grana/main/docs/prints/0-desktop.jpg" alt="Tela inicial do grana"></a>

### [grana](https://github.com/Gabriel-Ferrari/grana)

Finanças pessoais com infraestrutura 100% gratuita. Lança gastos sozinho a partir das notificações dos bancos no Android e importa via Open Finance.

`Angular` `Supabase` `Postgres` `Cloudflare Workers` `Kotlin`

[App](https://grana.ferrari-gabriel2002.workers.dev) · [Código](https://github.com/Gabriel-Ferrari/grana)

</td>
<td width="50%" valign="top">

<a href="https://ycarexecutive.com.br"><img src="https://raw.githubusercontent.com/Gabriel-Ferrari/ycar-site/main/docs/prints/inicio-computador.webp" alt="Página inicial da YCar Executive"></a>

### [ycar-site](https://github.com/Gabriel-Ferrari/ycar-site)

Freelance para a YCar Executive, transporte executivo em São Paulo. Pré-renderizado, em 3 idiomas, com reserva direto no WhatsApp e painel para o cliente editar textos e fotos. PageSpeed: 100 em desempenho (mediana de 5 execuções no celular), acessibilidade, práticas recomendadas e SEO.

`Angular 22` `SSG` `Signals` `Cloudflare Workers`

[Site](https://ycarexecutive.com.br) · [Código](https://github.com/Gabriel-Ferrari/ycar-site)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### [mini-transferencias-aws](https://github.com/Gabriel-Ferrari/mini-transferencias-aws)

Estudo de AWS serverless: fluxo de transferência bancária com fila, consumidor idempotente e eventos, implantado numa conta própria. API Gateway e Lambda em Python, SQS com DLQ, DynamoDB single-table, EventBridge e a mesma API em FastAPI no ECS Fargate, tudo em AWS CDK, com testes em pytest.

`AWS CDK` `Lambda` `SQS` `DynamoDB` `EventBridge` `ECS Fargate` `Python`

[Código](https://github.com/Gabriel-Ferrari/mini-transferencias-aws)

</td>
</tr>
</table>

## Contribuições

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Gabriel-Ferrari&theme=github-dark-blue&hide_border=true&locale=pt_BR">
  <img src="https://streak-stats.demolab.com?user=Gabriel-Ferrari&hide_border=true&locale=pt_BR" alt="Sequência de contribuições">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Gabriel-Ferrari/Gabriel-Ferrari/output/github-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/Gabriel-Ferrari/Gabriel-Ferrari/output/github-snake.svg" alt="Cobrinha comendo o gráfico de contribuições">
</picture>

</div>
