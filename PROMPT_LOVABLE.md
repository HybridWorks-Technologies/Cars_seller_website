# Prompt detalhado para criar website de montra de carros no Lovable

Cria uma aplicação web completa para um **stand de carros**, com foco em **montra pública** e **backoffice privado**. O objetivo é converter visitantes em leads e permitir gestão simples do inventário.

## 1) Objetivo do produto
- Site público sem login para visitantes.
- Backoffice separado com login apenas para admin.
- Integração com Supabase para dados e autenticação.
- UX moderna, rápida e responsiva (mobile-first).

---

## 2) Estrutura de páginas

### A. Página pública `/` (Home / Lista de Carros)
Construir uma home que mostre todos os veículos disponíveis em cards responsivos.

**Cada card deve incluir:**
- Imagem principal
- Marca + modelo
- Ano
- Quilometragem
- Preço (formato local, ex.: `€ 19.900`)
- Botão **"Ver Detalhes"** que navega para `/carro/:id`

**Funcionalidades:**
- Pesquisa por texto (marca/modelo)
- Filtros opcionais: preço, ano, quilometragem, combustível, transmissão
- Ordenação: preço (asc/desc), ano (novo/antigo), quilometragem (menor/maior)
- Paginação ou load-more
- Estados de UI: loading, vazio (“Sem veículos disponíveis”), erro

**Dados:**
- Ler da tabela `vehicles` no Supabase
- Mostrar apenas veículos com `status = 'available'`
- Nenhum login deve aparecer nem ser exigido

**Chatbot:**
- Widget de chatbot sempre acessível (popup canto inferior ou sidebar colapsável)
- Permitir perguntas sobre veículos e captação de lead
- Se não houver IA integrada, criar fallback com FAQ + formulário curto
- Guardar leads gerados pelo chatbot na tabela `leads`

---

### B. Página pública `/carro/:id` (Detalhe do Carro)
Página dinâmica que recebe o ID via URL e carrega dados do veículo.

**Mostrar:**
- Galeria de imagens (slider + thumbnails)
- Marca, modelo, versão
- Ano
- Quilometragem
- Preço
- Combustível
- Transmissão
- Potência/cilindrada (se existir)
- Descrição completa
- Extras/equipamentos (lista)

**CTA e lead form:**
- Bloco de contacto visível com formulário:
  - Nome (obrigatório)
  - Email (obrigatório, validar formato)
  - Mensagem (obrigatório)
- Ao submeter:
  - Inserir em `leads` no Supabase **OU** enviar para webhook do n8n
  - Associar `vehicle_id`
  - Mostrar feedback de sucesso/erro

**Sem login nesta página.**

---

### C. Backoffice privado `/backoffice`
Área separada da montra pública, protegida por autenticação.

**Acesso:**
- Login com Supabase Auth (email/password ou magic link)
- Redirecionar não autenticados para `/backoffice/login`
- Esta área não deve ser exibida em menus públicos

**Funcionalidades admin:**
1. Listar todos os veículos (incluindo não disponíveis)
2. Criar novo veículo (formulário completo)
3. Editar veículo existente
4. Apagar veículo
5. Upload de múltiplas fotos
6. Alterar status (`available`, `reserved`, `sold`)

**Campos no formulário de veículo:**
- Marca, modelo, versão
- Ano
- Quilometragem
- Preço
- Combustível
- Transmissão
- Cor
- Descrição
- Lista de extras
- Status
- Fotos (array de URLs no DB)

---

## 3) Base de dados Supabase

### Tabela `vehicles`
Sugestão de colunas:
- `id` (uuid, pk)
- `brand` (text)
- `model` (text)
- `version` (text)
- `year` (int)
- `mileage` (int)
- `price` (numeric)
- `fuel_type` (text)
- `transmission` (text)
- `color` (text)
- `description` (text)
- `features` (text[])
- `photos` (text[])  ← array de URLs
- `status` (text, default `available`)
- `created_at` (timestamp)
- `updated_at` (timestamp)

### Tabela `leads`
Sugestão de colunas:
- `id` (uuid, pk)
- `vehicle_id` (uuid, fk nullable)
- `name` (text)
- `email` (text)
- `message` (text)
- `source` (text: `form_detail`, `chatbot`, etc.)
- `created_at` (timestamp)

---

## 4) RLS e segurança (obrigatório)
Ativar RLS e aplicar políticas:

### `vehicles`
- **SELECT público:** permitido apenas quando `status = 'available'`
- **INSERT/UPDATE/DELETE:** apenas utilizadores autenticados (admin)

### `leads`
- **INSERT público:** permitido para captar contactos (com validações)
- **SELECT/UPDATE/DELETE:** apenas admin autenticado

Adicionar validações no frontend e backend para evitar spam (ex.: rate limit simples, honeypot opcional).

---

## 5) Design e UX
- Visual clean, premium, orientado a conversão
- Destaque para imagens e preço
- Layout responsivo (mobile/tablet/desktop)
- Componentes com bom contraste e acessibilidade básica (labels, focus states)
- Performance: lazy-load de imagens, skeleton loaders
- SEO básico:
  - Title/description por página
  - Open Graph
  - URL amigável

---

## 6) Fluxos principais

### Fluxo visitante
`Home (/)` → filtra veículos → `Detalhe (/carro/:id)` → envia formulário/chatbot → lead gravado em `leads`

### Fluxo admin
`/backoffice/login` → autentica → `/backoffice` → cria/edita/apaga veículos → publica status

---

## 7) Requisitos técnicos de implementação
- Conectar projeto ao Supabase (URL + anon key por variáveis de ambiente)
- Separar camadas: componentes UI, serviços de dados, validações
- Tratar estados de erro de rede e DB
- Código organizado para manutenção futura

---

## 8) Critérios de aceitação (checklist)
- [ ] Site público sem qualquer login visível
- [ ] Home lista apenas veículos `available`
- [ ] Página de detalhe funcional por ID
- [ ] Formulário cria lead em `leads` ou n8n
- [ ] Chatbot acessível em páginas públicas
- [ ] Backoffice protegido por login e fora da navegação pública
- [ ] CRUD completo de veículos no backoffice
- [ ] Upload múltiplo de imagens funcional
- [ ] RLS configurado corretamente
- [ ] Layout responsivo e usável em mobile

---

## 9) Entregáveis esperados
- Páginas públicas (`/`, `/carro/:id`)
- Área privada (`/backoffice`, `/backoffice/login`)
- Integração Supabase (tabelas + políticas)
- Formulário de lead e chatbot com captação
- UI pronta para produção (com estados de loading/erro/vazio)

> Importante: o visitante nunca deve precisar de autenticação. Apenas o admin acede ao backoffice.
