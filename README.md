# Robô de Atendimento no WhatsApp para Concessionária

Assistente de IA que atende os clientes de uma concessionária pelo WhatsApp 24 horas por dia: mostra os carros com foto e preço, agenda test drives, lembra o cliente da visita, manda parabéns no aniversário e mostra ao gerente quantas vendas vieram do robô.

**▶ Demonstração:** https://brendacarmosa-create.github.io/robo-concessionaria-n8n/

![Relatório semanal enviado ao gerente](relatorio/email.jpg)

## Tecnologias e para que cada uma serve

| Tecnologia | Uso no projeto |
|---|---|
| **n8n** | Orquestra tudo: recebe as mensagens, chama a IA, consulta e grava nas bases, envia lembretes e relatórios |
| **Gemini 3.1 Flash-Lite** | A inteligência da assistente: entende a pergunta do cliente e escreve a resposta com base no estoque |
| **WhatsApp Cloud API (Meta)** | Canal de conversa com o cliente: recebe as mensagens e envia respostas, fotos, lembretes e parabéns |
| **VPS (Hostinger)** | Servidor onde o n8n fica ligado 24h, com endereço público para o WhatsApp alcançar |
| **Google Sheets** | Bases que a loja edita: carros, clientes, visitas, vendas (conversão), simulações e perguntas sem resposta |
| **PostgreSQL** | Memória das conversas (o robô lembra o cliente mesmo dias depois) e contador do limite diário de uso da IA |
| **Hospedagem de imagens** | Fotos dos carros com link público, enviadas pelo WhatsApp junto com modelo e preço |
| **Gmail** | Envio do relatório semanal para o gerente |
| **GitHub Pages** | Página de demonstração com o chat da assistente |

## Fluxos no n8n

1. **Atendimento:** recebe a mensagem, cadastra o cliente pelo telefone, responde com a IA, envia a foto do carro e agenda a visita.
2. **Lembretes de visita:** confirma a visita 2 dias antes e lembra o cliente no dia, perto do horário.
3. **Aniversário:** envia parabéns só para quem autorizou receber mensagens (LGPD).
4. **Relatório semanal:** toda segunda, envia ao gerente leads, visitas, vendas, taxa de conversão e faturamento vindos do robô.
5. **Chat do site:** liga a página de demonstração à IA de verdade (webhook do n8n + Gemini), incluindo a simulação de financiamento.

**Simulação de financiamento:** a assistente oferece a simulação, pede nome, entrada, prazo, carro na troca e autorização, e o n8n calcula a parcela estimada pela Tabela Price com a taxa de referência da loja. O pedido vai para a aba Simulações e o vendedor é avisado no WhatsApp. A taxa real e a aprovação vêm do banco.

## Relatórios

- **Vendas do robô:** o vendedor marca na aba Conversão quem comprou, e o relatório mostra o que a assistente trouxe para a loja.
- **Perguntas sem resposta:** o que a assistente não sabe, ela não inventa: avisa o cliente e registra a pergunta no Google Sheets. A loja analisa as dúvidas mais frequentes e ensina as respostas ao robô.

## Regras da assistente

- Nunca inventa carro, preço ou condição; só oferece o que está disponível.
- Desconto, financiamento e avaliação de troca vão para um vendedor.
- Tem limite diário de uso da IA: passou do limite, o cliente é encaminhado a um vendedor.

## Estrutura do repositório

```
index.html   página de demonstração
n8n/         fluxos para importar no n8n
dados/       bases em CSV (uma aba do Google Sheets por arquivo)
fotos/       fotos dos carros
relatorio/   modelo do e-mail de relatório
```

## Sobre os dados

Clientes, visitas e vendas são fictícios, criados para teste. As fotos dos veículos são imagens ilustrativas obtidas na internet e pertencem aos seus donos; no uso real, a assistente envia as fotos do estoque da própria loja.

---

Projeto de **Brenda Carmosa** · Economia + Dados · São Luís - MA · [Portfólio](https://brendacarmosa-create.github.io) · [LinkedIn](https://www.linkedin.com/in/brenda-carmosa-30208b361/)
