# GitReads

<div align="center">
  <img src="public/papyr-logo-light.png" alt="Logoya GitReads" width="120" />
  
  <h3>Pelên READMEyê Keşf Bike, ji Nû ve Xeyalkirî</h3>
  
  <p>Belgeyên GitHubê veguherîne ezmûneke xwendinê ya bi xweşikî rêkxistî, bi nîşankirin û navîgasyona jîr</p>
  
  ![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white) ![License](https://img.shields.io/badge/License-MIT-green.svg)
</div>

[English](README.md) · Kurmancî

---

## Nêrîna Giştî

GitReads pelên READMEyê yên GitHubê vediguherîne belgeyên bi xweşikî formatkirî û bi hêsanî gerbar, bi kapasîteya nîşankirinê ya mayînde. Çi tu projeyên çavkaniya vekirî keşf bikî, çi karê xwe belge bikî, GitReads ezmûneke xwendinê ya spehî pêşkêş dike: navîgasyona jîr, lêgerîneke bihêz û derfeta nîşankirin û şîrovekirina beşên girîng ku di navbera sessionan de dimînin.

**Di vê guhertoyê de nû**: Nîşankirina bi rengan a bi sê astên pêşengiyê, rûpelkirina otomatîk ji bo belgeyên mezin û sessionên mayînde yên 24 saetan.

## Taybetmendî

| Taybetmendî | Danasîn |
|---------|-------------|
| **Navîgasyona Jîr** | Naveroka otomatîk çêkirî bi beşên vekirî/girtî ji bo gerandina bê zehmet |
| **Lêgerîna Pêşketî** | Lêgerîna di cih de di nav belgeyan de bi encamên yekser |
| **Nîşankirina Mayînde** | Nivîsê bi pêşengiyên rengîn nîşan bike ku di navbera sessionan de dimînin |
| **Guherandina Branchê** | Pelên READMEyê ji her branchekê bê navber bibîne |
| **Rêvebirina Sessionê** | Sessionên ewle yên 24 saetan bi şopandina çalakiyê ya otomatîk |
| **Piştgiriya Rûpelkirinê** | Pelên READMEyê yên mezin li rûpelên birêvebirbar tên parvekirin |
| **Piştgiriya Tevahî ya Markdownê** | Renderkirina dewlemend bi rengkirina kodê, tablo, wêne û lînkan |
| **Sêwirana Responsive** | Ezmûneke baştirkirî li ser desktop, tablet û amûrên mobîl |

## Destpêka Bilez

### Pêdivî

- **Node.js** 20.x an bilindtir
- **npm** an **yarn**
- **GitHub Personal Access Token** (bijarte, ji bo sînorên rêjeya APIyê yên bilindtir)

### Sazkirin

1. **Depoyê clone bike**

```bash
git clone https://github.com/HappyHackingSpace/git-reads.git
cd git-reads
```

2. **Pêdiviyan saz bike**

```bash
npm install
```

3. **Guherbarên hawîrdorê mîheng bike**

```bash
cp .env.example .env
```

Pelê xwe yê `.env` biguherîne:

```env
# Optional: Increases GitHub API rate limits (60 → 5000 requests/hour)
VITE_GITHUB_TOKEN=your_github_token_here

# Required for session management and highlighting features
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

4. **Serverê pêşdebirinê dest pê bike**

```bash
npm run dev
```

5. **Geroka xwe veke**

Here `http://localhost:5173`

### Avakirina Productionê

```bash
npm run build
npm run preview
```

## Bikaranîn

1. **URLa depoyekê binivîse**  
   Mînak: `https://github.com/happyhackingspace/awesome-hackathon`

2. **Bi hêsanî bigere**  
   Naveroka sidebarê bi kar bîne da ku di navbera beşan de biçî

3. **Bi jîrî lê bigere**  
   Bi barika lêgerînê naveroka taybet yekser bibîne

4. **Beşên girîng nîşan bike**  
   Nivîsê hilbijêre û ji sê astên pêşengiyê yekê bibijêre:
   - **Nizm** (Kesk): Agahiyên giştî
   - **Navîn** (Porteqalî): Hûrguliyên girîng
   - **Bilind** (Sor): Naveroka krîtîk
   
   Nîşankirinên te bi awayekî otomatîk tên tomarkirin û di navbera sessionan de dimînin

5. **Branchan biguherîne**  
   Bi menuya daketî belgeyan ji branchên cuda bibîne

6. **Di nav rûpelan de bigere**  
   Ji bo pelên READMEyê yên mezin, kontrolên rûpelkirinê yên li jor û jêrê naverokê bi kar bîne

## Stacka Teknîkî

<table>
  <tr>
    <td><strong>Frontend</strong></td>
    <td>React 19, TypeScript, Vite</td>
  </tr>
  <tr>
    <td><strong>Şêwaz</strong></td>
    <td>Tailwind CSS 4, shadcn/ui, Radix UI</td>
  </tr>
  <tr>
    <td><strong>Rêgeh</strong></td>
    <td>React Router DOM</td>
  </tr>
  <tr>
    <td><strong>Markdown</strong></td>
    <td>react-markdown bi GitHub Flavored Markdown (GFM)</td>
  </tr>
  <tr>
    <td><strong>Danegeh</strong></td>
    <td>Supabase (PostgreSQL)</td>
  </tr>
  <tr>
    <td><strong>Anîmasyon</strong></td>
    <td>Framer Motion</td>
  </tr>
</table>

## Sazkirina Danegehê

Ji bo rêvebirina sessionan û taybetmendiyên nîşankirinê sazkirina danegehê pêwîst e.

### Sazkirina Pêşdebirina Herêmî

1. Li [supabase.com](https://supabase.com) hesabekî belaş çêke
2. Projeyeke nû çêke
3. Di dashboarda xwe de here **SQL Editor**
4. Pelên SQLê bi rêzê bixebitîne:
   - Yekem: `supabase/migrations/init_schema.sql`
   - Duyem: `supabase/migrations/highlights.sql`
5. Agahiyên têketinê ji **Project Settings → API** bistîne
6. Wan li pelê xwe yê `.env` zêde bike

**Nîşe**: Hemû pull request bi awayekî otomatîk li Vercelê bi gihîştina tevahî ya danegehê tên bicîhkirin, ji bo testkirina tevahî ya taybetmendiyan.

## Mîmariya Projeyê

### Rêvebirina Sessionê

GitReads ji bo rêvebirina rewşa bikarhêner rêbazeke li ser bingeha sessionan bi kar tîne:

- Session ji dema çêkirinê 24 saetan didomin
- Her session bi depo, branch û bikarhênerekî diyar ve girêdayî ye
- Nîşankirin bi sessionan ve girêdayî ne
- Session piştî 24 saetan bi awayekî otomatîk diqedin

### Pergala Nîşankirinê

Pergala nîşankirinê dihêle bikarhêner:

- Nivîsê hilbijêrin û astên pêşengiyê yên rengîn bidin
- Nîşankirinan bi offsetên tîpan ên rast tomar bikin
- Nîşankirinan di dema gerandina rûpelan de biparêzin
- Hemû nîşankirinan di bişkoka çalakiyê ya diherike (FAB) de bibînin
- Di nav naveroka rûpelkirî de rasterast biçin nîşankirinên taybet

### Rûpelkirin

Pelên READMEyê yên mezin bi awayekî otomatîk li parçeyên birêvebirbar tên parvekirin:

- Her parçe nêzî 20,000 tîpan e
- Kontrolên navîgasyonê li jor û jêr xuya dibin
- Nîşankirin rûpelan nas dikin û rast dimînin
- Lînkên naverokê di navbera rûpelan de digerin

## Beşdarî

Em beşdariyan bi kêfxweşî pêşwazî dikin! Çi rastkirina bugekê be, çi taybetmendiyeke nû an baştirkirina belgeyan, alîkariya te tê qedirgirtin.

### Destpêk

1. Depoyê **fork bike**
2. Branchekê taybetmendiyê **çêke**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. Guhertinên xwe **bike**
4. Bi peyamên zelal **commit bike**
   ```bash
   git commit -m "Add: amazing new feature"
   ```
5. Bo forka xwe **push bike**
   ```bash
   git push origin feature/amazing-feature
   ```
6. Pull Requestekê **veke**

### Rêbernameyên Beşdariyê

- Şêwaza kodê ya heyî û peymanên TypeScriptê bişopîne
- Piştrast bike ku komponent gihîştbar in (etîketên ARIA, navîgasyona bi klavyeyê)
- Li ser gelek gerokan test bike (Chrome, Firefox, Safari)
- Sêwirana responsive li ser mezinahiyên cuda yên ekranê kontrol bike
- Peyamên commitê yên ravekar bi van pêşgiran binivîse:
  - `Add:` ji bo taybetmendiyên nû
  - `Fix:` ji bo rastkirina bugan
  - `Update:` ji bo nûkirina taybetmendiyên heyî
  - `Refactor:` ji bo refactorkirina kodê
  - `Docs:` ji bo guhertinên belgeyan

Ji bo rêbernameyên berfireh, li [CONTRIBUTING.md](CONTRIBUTING.md) binêre.

### Testkirina Guhertinên Xwe

| Cureyê Testê | Rêbaz | Kengî Bikar Bînî |
|--------------|--------|-------------|
| **Testkirina Herêmî** | `npm run dev` bixebitîne | Guhertinên UI/UX, şêwaz, komponent |
| **Testkirina Tevahî** | Ji bo pêşdîtina Vercelê PRekê push bike | Rêvebirina sessionan, taybetmendiyên danegehê, entegrasyon |

### Avahiya Projeyê

```
git-reads/
├── src/
│   ├── components/       # Reusable React components
│   │   ├── document/     # Document-specific components
│   │   ├── highlights/   # Highlighting system components
│   │   ├── landing/      # Landing page components
│   │   ├── layout/       # Layout components
│   │   └── ui/           # Base UI components (shadcn/ui)
│   ├── contexts/         # React context providers
│   ├── hooks/            # Custom React hooks
│   ├── lib/              # External service integrations
│   │   ├── github/       # GitHub API integration
│   │   ├── highlights/   # Highlight management
│   │   ├── markdown/     # Markdown parsing and rendering
│   │   └── session/      # Session management
│   ├── pages/            # Route page components
│   ├── types/            # TypeScript type definitions
│   └── utils/            # Helper functions and utilities
├── database/             # Database schema documentation
├── supabase/             # Supabase migration files
├── public/               # Static assets (images, icons)
└── ...config files
```

## Çareserkirina pirsgirêkan

<details>
<summary><strong>Sînorê rêjeya APIyê hate derbaskirin</strong></summary>

- GitHub Personal Access Tokenekê li pelê xwe yê `.env` zêde bike
- Yekê li [github.com/settings/tokens](https://github.com/settings/tokens) çêke
- Tenê gihîştina xwendinê ya depoyên giştî pêwîst e
</details>

<details>
<summary><strong>Port 5173 jixwe tê bikaranîn</strong></summary>

- Pêvajoyê bikuje: `lsof -ti:5173 | xargs kill -9` (macOS/Linux)
- An jî portê di `vite.config.ts` de biguherîne
</details>

<details>
<summary><strong>Şaşiyên "Module not found"</strong></summary>

- `node_modules` jê bibe û ji nû ve saz bike: `rm -rf node_modules && npm install`
- Cacheya npmê paqij bike: `npm cache clean --force`
</details>

<details>
<summary><strong>Peyama dawîbûna sessionê</strong></summary>

- Session 24 saetan didomin
- Bi tenê URLa depoyeke nû binivîse da ku sessioneke nû çêbibe
- Nîşankirinên te yên berê bi sessiona kevn re têne parastin
</details>

<details>
<summary><strong>Nîşankirin xuya nabin</strong></summary>

- Piştrast bike ku guherbarên hawîrdorê yên danegehê rast hatine danîn
- Konsola gerokê ji bo şaşiyan kontrol bike
- Piştrast bike ku tu li heman rûpelê yî ku nîşankirin lê hatiye çêkirin
- Rûpelê nû bike û li barbûna nîşankirinan bisekine
</details>

## Lîsans

Ev proje di bin Lîsansa MIT de ye. Ji bo hûrguliyan li pelê [LICENSE](LICENSE) binêre.

## Lînk

- **Belge**: [CONTRIBUTING.md](CONTRIBUTING.md)
- **Issue**: [Bugekê rapor bike](https://github.com/HappyHackingSpace/git-reads/issues)
- **Pull Request**: [Kod beşdar bike](https://github.com/HappyHackingSpace/git-reads/pulls)
- **Nîqaş**: [Tevlî axaftinê bibe](https://github.com/HappyHackingSpace/git-reads/discussions)

## Spas

Bi dilsoziyê ji bo civaka çavkaniya vekirî hatiye avakirin. Spasiyeke taybet ji hemû beşdarên ku alîkariya baştirkirina GitReadsê dikin re.

---

<div align="center">
  <p>Bi ❤️ ji aliyê HappyHackingSpace ve hatiye çêkirin </p>
</div>