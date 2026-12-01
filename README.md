# TOCCA Rotas

Busca as notas fiscais de saída emitidas no **Tiny** (API v2), localiza os endereços no mapa e monta a
**rota de entrega** entre as notas selecionadas. Domínio: `rotas.tocca.com.br`.

Mesma base do CRM: Next.js 14 + Tailwind + Supabase + Vercel. Usa **o mesmo projeto Supabase do CRM**
(login com os mesmos usuários, só perfis ativos entram) e **o mesmo token do Tiny**.

## Colocar no ar (uma vez)

1. **Supabase (projeto do CRM)** → SQL Editor → rode `supabase/rotas_geocache.sql`.
   Cria só a tabela `rotas_geocache` (cache de endereços localizados); não mexe em nada do CRM.
   Depois rode também `supabase/rotas_salvas.sql` (rotas salvas) e `supabase/rotas_entregas.sql` (modo motorista).
2. **Vercel** → Add New Project → importe este repositório → em Environment Variables:

   | Variável | Valor |
   |---|---|
   | `NEXT_PUBLIC_SUPABASE_URL` | igual ao do CRM |
   | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | igual ao do CRM |
   | `TINY_API_TOKEN` | igual ao do CRM |
   | `GOOGLE_MAPS_API_KEY` | opcional, recomendado: chave restrita à Geocoding API (localização precisa) |
   | `ORIGEM_ENDERECO` | opcional: endereço de saída padrão (sem ela, usa a TOCCA) |

3. **Domínio**: em Settings → Domains da Vercel, adicione `rotas.tocca.com.br` e crie o CNAME
   `rotas` → `cname.vercel-dns.com` no DNS do domínio.
4. **Supabase** → Authentication → URL Configuration → adicione `https://rotas.tocca.com.br/**`
   em Redirect URLs.

## Uso

1. Escolha o período e clique em **Buscar notas**.
2. Marque as notas que vão sair para entrega.
3. Opcional: **📌 Adicionar ponto extra** para paradas que não são NF (coleta, banco, Correios…): nome, endereço,
   telefone e observação. Com a rota já montada, o ponto entra no fim; **🔄 Reotimizar rota** encaixa todos
   os pontos na melhor ordem (respeitando os horários, se houver).
4. Clique em **Montar rota**: o app localiza os endereços, otimiza a ordem e desenha o trajeto.
5. Se um pino ficar no lugar errado, **arraste-o**. A correção fica salva para todos.
6. **Horários:** informe a hora de saída e o tempo em cada parada; o roteiro mostra a chegada prevista em cada
   cliente. Em uma parada, clique em ⏰ para marcar "chegar entre X e Y" e depois em **🔄 Reotimizar**.
7. **Começar por uma parada:** clique em **1º** na parada desejada; ela vira a primeira e o resto é reotimizado
   a partir dela (fica 📌 e vale também para o 🔄 Reotimizar; clique de novo para soltar).
8. Troque a ordem com ↑ ↓, o seletor de posição, arrastando a linha ou com **Inverter sentido**.
9. **Salvar rota** (nome + data da entrega). As rotas ficam na aba **Rotas salvas**, visíveis para toda a equipe.
10. **📱 Modo motorista** (`/motorista/<id da rota>`): tela de celular com a próxima parada, Navegar, Ligar,
   WhatsApp e Entregue / Não entregue. A previsão se ajusta a cada entrega marcada.
11. **💬 WhatsApp** em cada parada: abre a conversa com o cliente com a previsão de chegada.
12. **Abrir no Google Maps** (no celular vira navegação), **Exportar CSV** ou **Imprimir romaneio**.

## Como funciona

| Parte | Serviço |
|---|---|
| Notas | `notas.fiscais.pesquisa` (tipo S), uma página por chamada; `nota.fiscal.obter` se faltar endereço. Ignora canceladas, rejeitadas e denegadas |
| Endereço | Endereço de entrega da nota; se não houver, o do cliente |
| Mapa | Google Geocoding (se houver `GOOGLE_MAPS_API_KEY`); senão Nominatim/OpenStreetMap e BrasilAPI (CEP). Cache em `rotas_geocache`; pino arrastado à mão tem prioridade |
| Google Maps | O link leva o endereço escrito (sem complemento); pinos ajustados à mão vão como coordenada |
| Rota | OSRM (`trip` otimiza a ordem; `route` segue a ordem de marcação). Com horários marcados, a ordem vem de uma busca local sobre a matriz de tempos do OSRM (`lib/horarios.ts`) |

## Limitações conhecidas

- Nominatim e o OSRM público são gratuitos e sem garantia de disponibilidade. Para volume maior, trocar por
  Google Maps/Mapbox ou um OSRM próprio (`OSRM_URL`).
- A precisão de cada endereço aparece na lista (`aprox. rua`, `aprox. CEP`, `só cidade`). Confira antes de sair.
- Cada link do Google Maps aceita até 11 pontos; rotas maiores saem em partes.

## Desenvolvimento

```bash
cp .env.example .env.local   # preencha
npm install
npm run dev
```
