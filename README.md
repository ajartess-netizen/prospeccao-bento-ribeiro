# Prospecção de clientes: Bento Ribeiro e setor offshore

Painel para encontrar negócios sem site próprio, entender o que cada um precisa e mandar uma proposta pronta pelo WhatsApp.

Feito por **Alexandre Junior | CEO @CREATIVEDESIGN.AJ**.

## O que tem aqui

- **1.256 negócios** levantados no Google Maps:
  - 800 negócios locais perto de Bento Ribeiro (RJ), em 7 bairros e 18 nichos (dentistas, veterinárias, salões, barbearias, restaurantes, oficinas, academias e outros).
  - 456 empresas do **setor offshore** e de **transporte e logística de pessoas**, em 22 cidades do litoral, do RJ ao CE.
- **Classificação da necessidade de cada negócio:**
  - sem site;
  - só rede social ou link de agendamento;
  - site com problema (fora do ar, não abre bem no celular, rodapé desatualizado);
  - site ok (oferta de artes para o Instagram).
- **Prévia gratuita e sem compromisso** para cada necessidade (logo, página inicial do site ou artes de exemplo). O opcional são 6 artes experimentais para o Instagram.
- **Mensagem personalizada** para cada negócio, com nota e avaliações do Google, o problema encontrado e a oferta certa.
- **Botão de WhatsApp** que abre a conversa com a mensagem já escrita.
- **Fila de envio** com limite de 20 por dia, status de cada lead (A contatar, Contatado, Respondeu, Fechado, Sem interesse, Sem WhatsApp) e opção para pular números sem WhatsApp.
- **Filtros** por nicho, bairro ou cidade, necessidade, prioridade e status, mais o gráfico "Onde falta site, por nicho".

## Como abrir

O painel é um único `index.html` que lê o `leads.json`. Ele precisa ser aberto por um servidor, não direto pelo arquivo, porque o navegador bloqueia a leitura do JSON em `file://`.

Com Python instalado:

```
python -m http.server 8000
```

Depois abra `http://localhost:8000` no navegador.

O status dos leads e o contador de envios ficam salvos no navegador de quem usa o painel.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O painel inteiro: visual, filtros, mensagens e fila de envio |
| `leads.json` | Os negócios levantados no Google Maps |

## Aviso

Os dados vêm de perfis públicos do Google Maps, levantados em dezembro de 2026, e podem ter mudado desde então. Use o envio com moderação: o WhatsApp pode bloquear números que mandam muitas mensagens para desconhecidos.
