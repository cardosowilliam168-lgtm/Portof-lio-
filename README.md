<div align="center">

<img src="assets/banner.png" alt="William Cardoso: Cyber Defense no Grupo Carrefour Brasil e Sistemas de Informação na FIAP" width="100%">

<br><br>

[![Site](https://img.shields.io/badge/Site-Portf%C3%B3lio-1E44A6?style=for-the-badge&logo=githubpages&logoColor=white)](https://cardosowilliam168-lgtm.github.io/portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-William%20Cardoso-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/william-cardoso-b5050537b/)
[![E-mail](https://img.shields.io/badge/E--mail-Fale%20comigo-121A2E?style=for-the-badge&logo=gmail&logoColor=white)](mailto:cardosowilliam168@gmail.com)
[![PDF](https://img.shields.io/badge/Portf%C3%B3lio-PDF-B87A00?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](Portfolio_William_Cardoso.pdf)

### Automação, integração de sistemas e IA aplicada à segurança

</div>

---

## 👋 Sobre mim

Nasci em Londres, cresci em Portugal e hoje moro em São Paulo. Estou no time de **Cyber Defense do Grupo Carrefour Brasil**, onde desenho e desenvolvo automações que tiram trabalho manual do time de segurança, e curso **Sistemas de Informação na FIAP**.

| 🛡️ Hoje | 🎓 Formação | 🌍 Idiomas | 📍 Onde |
|:---:|:---:|:---:|:---:|
| Estagiário de TI em Cyber Defense<br>**Grupo Carrefour Brasil** | Sistemas de Informação<br>**FIAP, 2025 a 2029** | Português nativo<br>**Inglês C2 (EF SET 78/100)** | São Paulo, SP<br>**Cidadania PT e UK** |

---

## 🛡️ Experiência

### Grupo Carrefour Brasil · Estagiário de TI em Cyber Defense
<sub>Setembro de 2026 até hoje · São Paulo · Programa Talentos do Futuro</sub>

Um exemplo do que eu construo: a liberação de dispositivos USB, que antes era manual, agora sai de um chamado no Jira e termina com a liberação automática.

```mermaid
flowchart LR
    A["📝 Chamado aberto<br/>hostname e categoria"] --> B["🔎 Análise<br/>“de acordo” do diretor"]
    B --> C["✅ Aprovação<br/>do time no Jira"]
    C --> D["⚙️ Cloud Run<br/>(GCP)"]
    D --> E["🛡️ API CrowdStrike<br/>USB liberado"]
    classDef done fill:#1E44A6,stroke:#1E44A6,color:#ffffff;
    classDef step fill:#F3F5F8,stroke:#1E44A6,color:#121A2E;
    class A,B,C step;
    class D,E done;
```

| Projeto | O que eu fiz | Stack |
|---|---|---|
| 🔌 **Liberação automática de USB** | Desenhei o fluxo da automação, as integrações por API e as etapas de aprovação dentro do chamado. | ![Jira](https://img.shields.io/badge/Jira-0052CC?logo=jira&logoColor=white) ![CrowdStrike](https://img.shields.io/badge/CrowdStrike-E01F3D) ![Cloud Run](https://img.shields.io/badge/Cloud%20Run-4285F4?logo=googlecloud&logoColor=white) |
| 🌐 **Liberação de URLs com IA** | Fluxo em pré-aprovação e aprovação. Desenhei a validação automática da URL com IA e VirusTotal antes da decisão do analista e mapeei os cenários de erro. | ![Netskope](https://img.shields.io/badge/Netskope-1C3B6C) ![VirusTotal](https://img.shields.io/badge/VirusTotal-394EFF?logo=virustotal&logoColor=white) ![Active Directory](https://img.shields.io/badge/Active%20Directory-555555) ![IA](https://img.shields.io/badge/IA-LLM-B87A00) |
| 🚨 **Canal de Abuso** | MVP que trata os e-mails da caixa abuse@ para proteger as marcas Carrefour, Atacadão e Sam's Club. Desenvolvo a automação a partir das regras desenhadas com o time. | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Cloud Run](https://img.shields.io/badge/Cloud%20Run-4285F4?logo=googlecloud&logoColor=white) ![Webhooks](https://img.shields.io/badge/Webhooks-555555) |

### Pingo Doce · Operação de loja
<sub>Portugal</sub>

Atendimento ao público e rotina operacional em uma das maiores redes de supermercados de Portugal. Foi onde aprendi trabalho em equipe, comunicação e como o varejo funciona na prática.

---

## ⭐ Projeto em destaque: UBS Fácil

<table>
<tr>
<td width="55%">
<a href="https://github.com/cardosowilliam168-lgtm/UbsFacilGs"><img src="assets/ubs-facil-app.jpg" alt="Telas do UBS Fácil: início, comprovante com QR Code e fila virtual"></a>
</td>
<td width="45%">

**Agendamento digital e fila virtual para Unidades Básicas de Saúde**, para ninguém precisar chegar de madrugada para conseguir uma consulta.

- ✅ MVP funcional com QR Code, fila virtual e painel da recepção
- 🧪 10 testes automatizados no GitHub Actions
- 🗺️ BPMN, protótipo, storyboard e backlog com Scrum

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

<sub>Global Solution 2026.2 da FIAP · desafio CitizenTech · ODS 3</sub>

[**Ver repositório**](https://github.com/cardosowilliam168-lgtm/UbsFacilGs)

</td>
</tr>
</table>

---

## 🎓 Projetos acadêmicos

| Projeto | Descrição | Tecnologias |
|---|---|---|
| 🚗 **Sentinela** | IA nas câmeras das rodovias para detectar veículos parados e acionar guincho ou ambulância, com dashboard de ocorrências. Challenge Motiva (FIAP e Motiva Rodovias). | IA, visão computacional, dashboard |
| 🖥️ **Monitoramento de máquinas remotas** | Simulação de monitoramento usando filas encadeadas. | ![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white) |
| 📚 **[Plataforma de cursos](https://github.com/cardosowilliam168-lgtm/cp01-Rm567157)** | Cursos, aulas, turmas e progresso do aluno, com composição e coleções. | ![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white) |
| 🐾 **[Clínica veterinária](https://github.com/cardosowilliam168-lgtm/cp02-Rm567157)** | Clientes, pets, consultas e histórico de atendimentos. | ![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white) |
| 🏋️ **[Academia](https://github.com/cardosowilliam168-lgtm/CP01-OOP-RM567157)** | Alunos, planos, treinos e exercícios. | ![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white) |
| 🧱 **Estruturas de dados** | Pilhas, filas e listas encadeadas com alocação dinâmica de memória. | ![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black) |
| 🎵 **Cena** | Plataforma de streaming para artistas independentes, planejada como startup em grupo. | Gestão de projetos |

---

## 🧰 Tecnologias

**Linguagens**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white)

**Nuvem e automação**<br>
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Cloud Run](https://img.shields.io/badge/Cloud%20Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![APIs REST](https://img.shields.io/badge/APIs%20REST-121A2E?style=for-the-badge&logo=postman&logoColor=white)

**Segurança**<br>
![CrowdStrike](https://img.shields.io/badge/CrowdStrike-E01F3D?style=for-the-badge)
![Netskope](https://img.shields.io/badge/Netskope-1C3B6C?style=for-the-badge)
![VirusTotal](https://img.shields.io/badge/VirusTotal-394EFF?style=for-the-badge&logo=virustotal&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-555555?style=for-the-badge)

**Ferramentas**<br>
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ%20IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white)
![Oracle SQL](https://img.shields.io/badge/Oracle%20SQL-C74634?style=for-the-badge)
![Bizagi](https://img.shields.io/badge/Bizagi-005A9C?style=for-the-badge)

---

## 📜 Formação e certificados

- 🎓 **Bacharelado em Sistemas de Informação**, FIAP · ago 2025 a jun 2029 (previsão) · bolsa por desempenho acadêmico
- 🇬🇧 **EF SET English Certificate**: C2 Proficient, 78/100 · nov 2026
- 🤖 **Inteligência Artificial Responsável**: FIAP Nano Course, 80h · set 2025
- 🌱 **Formação Social e Sustentabilidade**: FIAP Nano Course, 80h · set 2025

---

<div align="center">

### 📫 Vamos conversar

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/william-cardoso-b5050537b/)
[![E-mail](https://img.shields.io/badge/cardosowilliam168%40gmail.com-121A2E?style=for-the-badge&logo=gmail&logoColor=white)](mailto:cardosowilliam168@gmail.com)
[![Site](https://img.shields.io/badge/Site%20(PT%20%7C%20EN)-1E44A6?style=for-the-badge&logo=githubpages&logoColor=white)](https://cardosowilliam168-lgtm.github.io/portfolio/)

<sub>Este repositório também publica o site do portfólio pelo GitHub Pages (<code>index.html</code>).</sub>

</div>
