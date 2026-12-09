# Diário de macros e treino — código-fonte e guia de publicação

Aplicativo em um único arquivo (`index.html`, HTML + CSS + JavaScript, sem dependências externas além da fonte Archivo do Google Fonts).

## 1. Onde os dados ficam

O app escolhe o armazenamento sozinho, ao abrir:

| Onde o app está aberto | Armazenamento | Sincroniza entre dispositivos? |
|---|---|---|
| Link publicado no Claude, com a sua conta | Banco do próprio artifact, em área privada da sua conta (`data/users/<id>`) | Sim, em qualquer dispositivo logado na mesma conta |
| Link aberto por uma conta sem permissão de gravação | Navegador (localStorage) | Não |
| Arquivo `index.html` hospedado fora do Claude ou aberto localmente | Navegador (localStorage) | Não, a menos que você ligue o Supabase (seção 4) |

Em todos os casos, **Dados → Exportar** gera um JSON com alimentos, dias, perfil e metas; **Dados → Importar** recarrega esse arquivo em qualquer outra instância, com opção de manter ou substituir alimentos e dias repetidos.

## 2. Levar para outra conta Claude

1. Na conta atual: **Dados → Exportar tudo**.
2. Na outra conta, peça ao Claude: *“Publique uma cópia deste app”* e envie o `index.html` (ou o link do artifact). A cópia passa a pertencer à nova conta, com banco próprio.
3. Na cópia: **Dados → Importar**, marcando “Importar também perfil, objetivos e metas”.

## 3. Publicar fora do Claude e instalar como app

**Arquivos da pasta** (envie todos para o mesmo lugar): `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.

**GitHub Pages (gratuito):**
1. Crie uma conta em github.com com seu e-mail pessoal.
2. *New repository* → nome `diario-macros` → *Public* → *Create repository*.
3. *uploading an existing file* → arraste os 6 arquivos → *Commit changes*.
4. *Settings → Pages* → *Source: Deploy from a branch* → branch `main`, pasta `/ (root)` → *Save*. Em 1–2 minutos o endereço aparece: `https://seu-usuario.github.io/diario-macros/`.

**Instalar no celular:**
- **iPhone (Safari):** abra o endereço → Compartilhar → *Adicionar à Tela de Início*.
- **Android (Chrome):** abra o endereço → menu ⋮ → *Instalar app* (ou *Adicionar à tela inicial*).

O app abre em tela cheia, com ícone próprio, e funciona sem internet. Depois de instalar, abra-o **pelo ícone** e importe seus dados em **Dados → Importar**; no iPhone, o app da tela inicial guarda os dados separado do Safari.

**O que funciona fora do Claude:**
- Cadastro manual de alimentos, cálculos, recomendações, histórico, corrida, exportação e importação: igual.
- **Busca online pelo Open Food Facts:** por nome, por código de barras digitado ou, no Chrome do Android, lido pela câmera. Produtos vendidos no Brasil aparecem primeiro. O resultado abre no mesmo formulário de cadastro, para você conferir com a embalagem antes de salvar (origem: “Open Food Facts”, com o código do produto). A base é colaborativa: pode haver produtos ausentes ou valores incompletos, sinalizados no resultado.
- Não disponíveis: leitura de rótulo por foto e conversa com o Claude.

**Atualizações:** quando receber uma versão nova do `index.html`, substitua o arquivo no repositório (*Add file → Upload files*). Na próxima abertura com internet, o app atualiza sozinho, sem perder os dados.

## 4. Banco externo (Supabase) para sincronizar fora do Claude

> O adaptador abaixo não foi executado neste ambiente (sem acesso à internet). Teste antes de usar com dados reais.

**4.1. Tabelas e segurança (SQL Editor do Supabase):**

```sql
create table profiles (user_id uuid primary key references auth.users, data jsonb not null);
create table foods (id text primary key, user_id uuid not null references auth.users, data jsonb not null);
create table days (user_id uuid not null references auth.users, date text not null, data jsonb not null, primary key (user_id, date));

alter table profiles enable row level security;
alter table foods enable row level security;
alter table days enable row level security;
create policy own_profile on profiles for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy own_foods on foods for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy own_days on days for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

**4.2. No `index.html`:** adicione antes do `<script>` principal

```html
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.min.js"></script>
```

e troque a última linha (`Store.init();`) por:

```js
const SB = supabase.createClient("https://SEU-PROJETO.supabase.co", "SUA-CHAVE-ANON");
async function initSupabase(){
  let { data:{ session } } = await SB.auth.getSession();
  if(!session){
    const email = prompt("E-mail para entrar (você receberá um link):");
    if(email) await SB.auth.signInWithOtp({ email, options:{ emailRedirectTo: location.href } });
    return Store.startLocal("standalone");
  }
  const uid = session.user.id;
  const [p,f,d] = await Promise.all([
    SB.from("profiles").select("data").eq("user_id",uid).maybeSingle(),
    SB.from("foods").select("id,data").eq("user_id",uid),
    SB.from("days").select("date,data").eq("user_id",uid)
  ]);
  if(p.data) S.profile = Object.assign(defaultProfile(), p.data.data);
  S.foods = Object.fromEntries((f.data||[]).map(r=>[r.id, r.data]));
  S.days  = Object.fromEntries((d.data||[]).map(r=>[r.date, r.data]));
  const chk = r => { if(r.error) toast("Erro ao salvar: "+r.error.message); return !r.error; };
  Object.assign(Store, {
    mode:"cloud",
    saveProfile(){ return SB.from("profiles").upsert({user_id:uid, data:S.profile}).then(chk); },
    saveFood(x){ return SB.from("foods").upsert({id:x.id, user_id:uid, data:x}).then(chk); },
    deleteFood(id){ return SB.from("foods").delete().eq("id",id).then(chk); },
    saveDay(x){ return SB.from("days").upsert({user_id:uid, date:x.date, data:x}).then(chk); },
    deleteDay(date){ return SB.from("days").delete().eq("user_id",uid).eq("date",date).then(chk); }
  });
  setStatus("ok","Sincronizado no Supabase"); render();
}
initSupabase();
```

A chave *anon* pode ficar no código porque as políticas de RLS só deixam cada usuário ler e gravar as próprias linhas. Para importar os dados do Claude, use **Dados → Importar** depois do primeiro login.

## 5. Regras de cálculo

**Proporcionalidade.** Valor consumido = valor de referência × (quantidade consumida ÷ quantidade de referência). Com “peso da porção/unidade” preenchido, o app converte entre gramas e porções/unidades. Cada registro guarda os valores usados no dia; editar o alimento não altera o histórico, a menos que você marque “Atualizar também os registros”.

**Saldo energético.** Saldo = calorias consumidas − gasto total do dia (Garmin/dispositivo). Negativo = déficit; positivo = superávit. O gasto total já inclui TMB e exercícios, então nada é somado a ele. A TMB serve só de referência e de estimativa quando o gasto do dia não foi informado (TMB × fator do tipo de dia, ou média dos seus dias parecidos). O acumulado semanal exibido (painel do Dia e aba Semana) vai de segunda a domingo e usa apenas dias com alimentação **e** gasto total registrados. As proteções da recomendação continuam olhando os 7 dias anteriores ao dia analisado.

**Tipo de dia (carga).** Carga = duração × fator de intensidade (zona Z1–Z5 ou tipo de treino na corrida; leve/moderada/intensa nas demais). Faixas: descanso < 30, leve < 90, moderado < 180, intenso < 300, muito intenso ≥ 300. Intervalado, tempo run, ritmo ou Z4–Z5 com 30 min ou mais contam como “intenso”; longo (ou ≥ 90 min, ou ≥ 18 km) conta como “muito intenso”.

**Recomendação diária.**

| Tipo de dia | Carboidrato (g/kg) | Ajuste de energia: só reduzir gordura | Recomposição (reduzir gordura + ganhar massa) |
|---|---|---|---|
| Descanso | 3 (3–4) | −15% | −10% |
| Leve | 4 (3,5–5) | −10% | −5% |
| Moderado | 5 (4,5–7) | −5% | 0 |
| Intenso | 6 (5–8) | 0 | 0 |
| Muito intenso / longão | 7,5 (6–10) | 0 | 0 |

Proteína: 1,8 g/kg; 2,0 g/kg com objetivo de massa muscular, força ou composição; 2,2 g/kg quando há déficit. Gordura: o restante, entre 20% e 35% das kcal e no mínimo 0,8 g/kg. Objetivo de desempenho na corrida acrescenta 0,5 g/kg de carboidrato em dias intensos. Só ganho de massa: +5%.

**Proteções antes de qualquer déficit** (avaliadas nos 7 dias anteriores):

- déficit médio maior que 500 kcal/dia → meta de manutenção;
- déficit médio maior que 300 kcal/dia com carga alta nos últimos 3 dias → manutenção;
- carga alta nos últimos 3 dias ou treino intenso na véspera → déficit de no máximo 5%;
- em dia de treino, se carboidrato e gordura mínimos não cabem no gasto, a energia sobe (até ~10% acima do gasto antes de reduzir carboidrato, nunca abaixo do mínimo da faixa);
- superávit anterior **nunca** reduz a meta do dia (sem compensação).

**Contexto de corrida (Perfil → Minha corrida):**

- **Carregamento pré-prova:** nos 2 dias antes de provas de 21 km ou mais, carboidrato de 8 g/kg (10 g/kg a partir de 30 km) e sem déficit. Véspera de provas menores: sem déficit e carboidrato de pelo menos 5 g/kg.
- **Dia de prova:** tratado como treino intenso (ou muito intenso a partir de 18 km), mesmo sem atividade registrada.
- **Pós-prova:** sem déficit por 3 dias após 21 km ou mais e por 1 dia após 10 km.
- **Fase do treino:** polimento → sem déficit; pico de carga → déficit de no máximo 5%.
- **Volume:** corrida dos últimos 7 dias mais de 20% acima do volume habitual informado → déficit de no máximo 5% e alerta.
- História, alimentação nos treinos, lesões e melhores tempos não alteram o cálculo automático; vão como contexto para a conversa com o Claude.

**Conversa com o Claude (aba Dia):** envia perfil, % de gordura com data e método, objetivos, contexto de corrida, os últimos 14 dias, o dia seguinte planejado, a recomendação e os alertas. A conversa não é salva. Fora do Claude, o painel fica indisponível.

**% de gordura:** cada medida guarda data e método (bioimpedância, dobras, DEXA etc.). O Perfil mostra a última medição de gordura separada do último peso e avisa quando ela tem mais de 3 meses.

**Alertas:** déficit acumulado elevado; volume de corrida acima do habitual; prova nos próximos 7 dias; déficit alto para a carga semanal; carboidrato abaixo de 80% do recomendado em dias de treino moderado ou intenso; déficit acima de 25% do gasto num dia de treino.

Referências das faixas: consenso do COI sobre nutrição esportiva (Burke et al., 2011; Thomas, Erdman & Burke — ACSM/AND/DC, 2016) e posicionamento da ISSN sobre proteína (Jäger et al., 2017). As recomendações são estimativas, não prescrição.

## 6. Testes realizados

- `testes-calculo.js` e `testes-corrida.js` (Node): 24 + 12 verificações (as novas cobrem carregamento pré-prova, dia de prova, pós-prova, polimento, aumento de volume e data do % de gordura). As 24 originais cobrem de proporcionalidade, conversão de unidades, somas, classificação de treinos, saldo e acumulado, proteções de déficit, ausência de compensação, alertas, TMB, duplicidade. Rode com `node testes-calculo.js` e `node testes-corrida.js` (precisa extrair o bloco entre `/*CORE-START*/` e `/*CORE-END*/` para `core.js`).
- Teste de interface automatizado (Chromium, modo navegador): cadastro e bloqueio de duplicata, registro com cálculo proporcional, edição e exclusão, gasto total e saldo, atividade e recomendação, persistência após recarregar, exportação e importação em outro “dispositivo” (contexto de navegador novo), telas desktop, celular e modo escuro. Também: medidas de peso e gordura em datas diferentes, campos de corrida e provas, persistência desses dados e a conversa com o Claude (simulado no teste).
