# Robô de Atendimento no WhatsApp para Concessionária

Automação com **n8n + Gemini + WhatsApp Cloud API + Google Sheets** que atende os clientes de uma concessionária 24 horas por dia, mostra os carros com foto e preço, agenda test drives, lembra o cliente da visita, manda parabéns no aniversário e mostra ao gerente quantas vendas vieram do robô.

**▶ Demonstração:** https://brendacarmosa-create.github.io/robo-concessionaria-n8n/

![Relatório semanal enviado ao gerente](relatorio/email.jpg)

## O que o robô faz

| Fluxo | Quando roda | O que faz |
|---|---|---|
| 1 · Atendimento | A cada mensagem no WhatsApp | Cadastra o cliente pelo telefone, responde com IA consultando a aba Carros, envia a foto do carro e grava a visita agendada e registra as perguntas que não soube responder |
| 2 · Lembretes | De hora em hora | Pede confirmação 2 dias antes da visita e lembra no dia, perto do horário |
| 3 · Aniversário | Todo dia às 9h | Envia parabéns só para quem autorizou receber mensagens (LGPD) |
| 4 · Relatório | Toda segunda às 8h | Calcula leads, visitas, vendas, conversão e faturamento e envia um e-mail ao gerente |

Regras do agente: nunca inventa carro, preço ou resposta (o que não sabe vai para a aba Perguntas sem resposta, para a loja ensinar depois), só oferece carros disponíveis, e passa desconto, financiamento e avaliação de troca para o vendedor.

## Arquitetura

```
Cliente (WhatsApp) ⇄ WhatsApp Cloud API (Meta) ⇄ n8n (VPS, 24h) ⇄ Gemini (IA)
                                                   ⇅
                                  Google Sheets: Carros · Clientes · Visitas · Conversão · Perguntas sem resposta
                                                   ⇣
                                     Gmail: relatório semanal para o gerente
```

## Estrutura do repositório

```
index.html            página de demonstração (chat simulado, catálogo, fluxos e relatório)
n8n/                  os 4 fluxos para importar no n8n
dados/                as bases em CSV (importar no Google Sheets, uma aba por arquivo)
fotos/                fotos dos carros (c001.jpg … c012.jpg, sem o C007, que foi vendido e saiu do estoque)
relatorio/            modelo do e-mail de relatório (HTML e imagem)
```

## Como montar

1. **Planilha:** crie uma planilha no Google Sheets com as abas `Carros`, `Clientes`, `Visitas`, `Conversão` e `Perguntas sem resposta` e importe cada CSV da pasta `dados/` na aba de mesmo nome.
2. **Meta:** crie um app no [Meta for Developers](https://developers.facebook.com/), adicione o produto WhatsApp, pegue o *Phone number ID* e o token, e cadastre o seu WhatsApp como número de teste.
3. **Templates:** para os fluxos 2 e 3 (mensagens que a loja inicia), crie e aprove na Meta os templates `confirmar_visita`, `lembrete_visita_hoje` e `feliz_aniversario`.
4. **n8n:** importe os arquivos da pasta `n8n/` (Menu › *Import from File*), crie as credenciais (WhatsApp, Google Sheets, Gemini e Gmail) e troque os marcadores `COLE_AQUI_O_LINK_DA_SUA_PLANILHA` e `COLE_AQUI_O_PHONE_NUMBER_ID_DA_META`.
5. **Teste:** ative o Fluxo 1 e mande "oi" do seu WhatsApp para o número de teste.

> Os fluxos são modelos: depois de importar, confira cada nó (nomes das colunas, credenciais e o modelo do Gemini disponível na sua conta).

## Custo mensal estimado (infraestrutura)

| Item | Custo |
|---|---|
| VPS para o n8n (Hostinger KVM 1 ou 2) | R$ 29,99 a R$ 42,99 |
| Gemini Flash-Lite | cerca de R$ 17 |
| WhatsApp (1.000 respostas grátis por mês, depois cobrança por mensagem) | cerca de R$ 107 |
| **Total** | **cerca de R$ 155 a R$ 170 por mês** |

Cenário: 3.000 respostas do robô, 50 aniversários e 200 lembretes por mês, dólar a R$ 5,59 (dez/2026). Os preços mudam: confira antes de fechar com a loja.

## Sobre os dados e as imagens

Clientes, visitas e vendas são **fictícios**, criados para teste. As fotos dos veículos são **imagens ilustrativas** obtidas na internet (divulgação de montadoras e concessionárias) e pertencem aos seus donos. No uso real, o robô envia as fotos do estoque da própria loja.

---

Projeto de **Brenda Carmosa** · Economia + Dados · São Luís - MA · [Portfólio](https://brendacarmosa-create.github.io) · [LinkedIn](https://www.linkedin.com/in/brenda-carmosa-30208b361/)
