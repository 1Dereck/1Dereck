<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,55:0f172a,100:059669&height=200&section=header&text=Dereck%20Felipe%20Maciel%20Pereira&fontSize=34&fontColor=f8fafc&desc=Back-End%20%26%20Full-Stack%20Engineer%20%C2%B7%20PHP%20%26%20Laravel%20Ecosystem&descSize=16&fontAlignY=40&descAlignY=66&animation=fadeIn" alt="Dereck Felipe Maciel Pereira — Back-End & Full-Stack Engineer" />

  <br />

  <a href="https://dereck-dev.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Portf%C3%B3lio_Web-10B981?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfólio Web" />
  </a>
  <a href="https://dereck-dev.vercel.app/cv" target="_blank">
    <img src="https://img.shields.io/badge/Curr%C3%ADculo_A4%2FPDF-0F172A?style=for-the-badge&logo=readthedocs&logoColor=34D399" alt="Currículo A4 / PDF" />
  </a>
  <a href="https://www.linkedin.com/in/dereck-maciel/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:1dereck.dev@gmail.com">
    <img src="https://img.shields.io/badge/E--mail-1E293B?style=for-the-badge&logo=gmail&logoColor=34D399" alt="E-mail" />
  </a>
</div>

<br />

<p align="center">
  <strong>Construo sistemas web de alta confiabilidade do zero e modernizo arquiteturas legadas críticas.</strong><br />
  Engenharia de software no ecossistema <strong>PHP 8.5 / Laravel 13</strong> com foco em integridade de dados, tipagem estrita (<code>strict_types=1</code>), análise estática nível 8, testes automatizados e conformidade <strong>LGPD</strong>.
</p>

<p align="center">
  🏛️ <strong>Setor Público:</strong> Engenharia de sistemas e reengenharia de legado na <strong>DTI — Prefeitura Municipal de Fazenda Rio Grande (PR)</strong>.<br />
  ☁️ <strong>Comercial & SaaS:</strong> Produto SaaS em contrato recorrente ativo rodando <strong>100% Docker em Amazon Linux (AWS)</strong> com <strong>FrankenPHP + Caddy</strong>.
</p>

---

### 📊 Impacto em Produção

| 5+ Sistemas em Produção | 800+ Testes Automatizados | Larastan Level 8 | 40+ Unidades & 222 Setores |
| :---: | :---: | :---: | :---: |
| Setor Público (GovTech) & SaaS Comercial | Cobertura de regressão em Pest 5 e PHPUnit 12 | Análise estática estrita com 0 erros | Operação real atendendo a rede municipal |

---

### 🚀 Sistemas em Produção & Estudos de Caso

> *Grande parte dos sistemas em operação está em repositórios privados (setor público e contrato comercial). Os diagramas arquiteturais e estudos de caso completos estão disponíveis em **[dereck-dev.vercel.app](https://dereck-dev.vercel.app/)**.*

| Sistema | Contexto & Impacto | Stack Principal | Acesso |
| :--- | :--- | :--- | :---: |
| **Avaliação Psicossocial & Clima (SME)** | Plataforma NR-1 atendendo **40 unidades escolares**, 4 escalas científicas (115 itens), Privacy by Design (UUID v4 append-only + trava amostral `N ≥ 5`), **519 testes Pest** e laudos em PNG 300 DPI. | `PHP 8.5` `Laravel 13` `Filament v5` `Livewire v4` `Larastan Lv.8` | [Estudo de Caso](https://dereck-dev.vercel.app/) |
| **Núcleo da Mulher (Reengenharia)** | Migração completa de legado (Laravel 6 / jQuery) para Laravel 13 + Filament v5 preservando **100% das 45 tabelas históricas** (0 alterações destrutivas), RBAC fail-closed e **200+ testes (1.285 asserções)**. | `Laravel 13` `Filament v5` `MySQL 8` `PHPUnit 12` `@media print` | [Estudo de Caso](https://dereck-dev.vercel.app/) |
| **Acqua Master Lavanderia (SaaS & PDV)** | SaaS comercial em contrato mensal recorrente para gestão de OS, balcão e financeiro, rodando **100% em Docker sobre Amazon Linux (AWS)** com Octane Worker Mode e snapshots automáticos. | `Laravel 13` `Filament v5` `FrankenPHP` `Caddy` `Docker` `AWS` | [Online](https://acquamasterlavanderia.com.br/) |
| **Inventário TEC** | Controle patrimonial de TI em **222 setores municipais** com leitura de plaquetas via **OCR client-side** no navegador, confirmação sonora e **96 testes Pest**. | `Laravel` `MySQL 8` `Tesseract.js` `Web Audio API` `Pest` | [Portal](https://inventario.fazendariogrande.pr.gov.br/login) |
| **EDS-SME (Termos LGPD)** | Digitalização de termos de imagem e voz na rede municipal, eliminando **~33.000 formulários em papel/evento** com trilha auditável de revogação LGPD. | `PHP 8.5` `Laravel` `MySQL 8` `Tailwind CSS` `LGPD` | [Portal](https://eds-sme.fazendariogrande.pr.gov.br/login) |

---

### 🛠️ Stack Técnica por Camada

| Camada | Tecnologias & Práticas |
| :--- | :--- |
| **Core & Back-End** | PHP 8.5 (`strict_types=1`), Laravel 13, Clean Architecture & DDD, Design Patterns (GoF), APIs REST & PSRs, Single-Action Classes, DTOs & Backed Enums, Policies/Gates, Filas/Jobs & Eventos |
| **Interface & Painéis** | FilamentPHP v5, Livewire v4, Alpine.js, Tailwind CSS v4, Flux UI, Layouts Oficiais A4 (`@media print`), Chart.js & HTML5 Canvas |
| **Dados, Infra & Cloud** | MySQL 8, SQLite (Testes), Docker & Docker Compose, Laravel Octane + FrankenPHP (Worker Mode), Caddy (HTTPS/HTTP3 automático), AWS Lightsail (Amazon Linux), AWS Budgets & FinOps, GitLab & GitHub Actions CI |
| **Qualidade & Segurança** | Pest PHP 5 / PHPUnit 12 (TDD & BDD), Larastan / PHPStan Level 8, Laravel Pint, RBAC Fail-Closed, LGPD (Privacy by Design), Backups & Snapshots Automáticos |

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,laravel,mysql,sqlite,tailwind,alpinejs,vite,aws,docker,linux,git,github,gitlab,githubactions" alt="Stack Principal" />
</p>

---

### ⚙️ Padrão de Engenharia & Pipeline CI

```bash
$ pint --test                     # ✓ PASS — PSR-12 / Laravel code style
$ phpstan analyse --level=8       # ✓ 0 errors — strict_types=1 + Larastan Lv. 8
$ pest --parallel                 # ✓ 800+ passed — TDD/BDD & regression suites
$ frankenphp run --worker         # ✓ HTTP/3 READY — Octane Worker Mode + Caddy TLS
```

---

### 🎓 Formação, Certificações & Direcionamento

- **Graduação:** Bacharelado em Engenharia de Software — **UniCesumar** *(previsão de conclusão: Dez/2027)*
- **Próximo Passo:** Pós-Graduação / Especialização em **Arquitetura de Software** *(Clean Architecture, DDD e alta disponibilidade)*
- **Certificações:** **56+ certificações** em Back-End PHP/Laravel, Arquitetura, TDD, Docker e AWS Cloud → [Ver credenciais no LinkedIn](https://www.linkedin.com/in/dereck-maciel/details/certifications/)
- **Idiomas:** Português (Nativo) · Inglês Técnico *(documentação oficial, RFCs e código-fonte)*

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:059669,55:0f172a,100:020617&height=100&section=footer" alt="Footer" />
</div>
