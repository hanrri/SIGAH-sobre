# SIGAH

**Um painel acadêmico para estudantes da UFPI.** O SIGAH busca seus dados no SIGAA (turmas, notas, faltas, provas, entregas e biblioteca) e mostra o que importa numa tela só, que funciona bem no computador e no celular.

<p align="center">
  <img src="img/tutorial/14-celular-hoje.png" alt="Tela inicial do SIGAH no celular" width="32%">
  &nbsp;&nbsp;
  <img src="img/tutorial/15-celular-entregas.png" alt="Provas e entregas no celular" width="32%">
</p>

> Projeto independente, **sem vínculo oficial com a UFPI ou com a STI**. As imagens usam um aluno e um curso inventados.

**Quer ver como usar?** Veja o [tutorial com as telas](TUTORIAL.md).

---

## Feito também para o celular

O SIGAH foi projetado para o celular desde o começo, além do computador:

- **barra de navegação embaixo**, ao alcance do polegar;
- **painéis que sobem de baixo**, como num app;
- **botões e campos do tamanho do dedo**;
- **dá para instalar como app**: no navegador do celular, é só usar "Adicionar à tela inicial".

Ver as aulas do dia, conferir uma nota ou checar quantas faltas ainda pode ter leva poucos toques.

---

## O que ele faz

| Tela | O que mostra |
| --- | --- |
| **Hoje** | As aulas do dia, as próximas entregas e o que está pedindo atenção, como uma matéria perto do limite de faltas. |
| **Grade** | A semana inteira, com horário, sala e professor. |
| **Entregas** | Tarefas da Turma Virtual e provas, com prazo, filtros e busca. Dá para cadastrar as suas próprias provas, tarefas e eventos, marcar como feita e enviar o trabalho. |
| **Notas** | As notas por unidade e uma calculadora do que falta para passar direto ou ir à prova final. |
| **Faltas** | Quanto você já faltou em cada matéria e quanto ainda pode faltar. |
| **Biblioteca** | Os livros emprestados, os prazos e a renovação. |
| **Planejar** | Monta os próximos semestres com as turmas oferecidas, conferindo pré-requisitos e choques de horário. Dá para comparar caminhos diferentes e ver o fluxograma do curso. |
| **Agenda** | Um link para assinar no Google Agenda ou no calendário do iPhone, com aulas, provas e entregas. |

---

## Por dentro

### Stack

| Parte | Tecnologia |
| --- | --- |
| Interface | PWA em HTML, CSS e JavaScript puros, sem framework e sem etapa de build. Instalável como app. |
| API | Python com FastAPI |
| Dados | SQLite em modo WAL, com um banco separado para cada conta |
| Coleta no SIGAA | Playwright com Chromium sem interface, lendo as páginas como um aluno navegaria |
| Processamento de imagens | Motor próprio em C++17, sem dependências externas |
| Testes | `unittest`, testes de interface com Playwright e testes do motor em C++, rodando no GitHub Actions a cada push |

### Arquitetura

```mermaid
flowchart LR
    U["Celular ou computador<br>(PWA)"] -->|HTTPS| API["API<br>FastAPI"]
    API --> DB[("SQLite<br>um banco por conta")]
    API --> FILA["Fila de navegadores<br>Playwright + Chromium"]
    FILA -->|"só quando a pessoa pede"| SIGAA["SIGAA"]
    API --> PDI["Motor de imagens<br>C++17"]
    API --> ICS["Agenda por link<br>(.ics)"]
```

### Decisões de projeto

- **Consultar o SIGAA só quando a pessoa pede.** Não há coleta em segundo plano por padrão. Cada conta sincroniza no máximo a cada 10 minutos, e no máximo dois navegadores rodam ao mesmo tempo no servidor inteiro, para não sobrecarregar o sistema da universidade.
- **Não guardar a senha.** Ela fica só na memória, ligada à sessão, e expira em algumas horas. O custo é pedir a senha de novo de vez em quando.
- **Um banco por conta**, em vez de um banco com uma coluna de dono. Apagar uma conta é apagar uma pasta, e um erro de consulta não mistura dados de pessoas diferentes.
- **Interface sem framework.** Menos dependências para manter e auditar, e a página carrega rápido no celular.
- **Planejador com dados públicos.** Matriz curricular, pré-requisitos e oferta de turmas vêm do portal público do SIGAA e ficam em cache, compartilhados entre as contas do mesmo curso.

### Segurança

- Senha do SIGAA só na memória do servidor, nunca em disco, banco ou log.
- Sessões com cookie `HttpOnly` e `SameSite`, identificador aleatório de 256 bits, e o login guardado na sessão cifrado com AES-GCM.
- Proteção contra CSRF e cabeçalhos de segurança (CSP, HSTS, `X-Frame-Options`).
- Limite de tentativas de login e acesso só por convite de uso único.
- Link da agenda com código aleatório: o servidor guarda só o hash dele.
- Logs sem nome, matrícula, notas ou faltas.
- Backup diário criptografado.
- Motor de imagens com limites de tamanho e de memória para arquivos enviados.

---

## Sua senha e seus dados

- **A senha do SIGAA não é gravada** em lugar nenhum: nem em arquivo, nem em banco de dados, nem em log. Ela fica só na memória do servidor por algumas horas e depois é esquecida.
- **Os dados de cada pessoa ficam separados**, cada conta com o próprio banco, e o app nunca mostra os dados de uma conta para outra. Quem administra o servidor tem acesso técnico a eles, como em qualquer serviço on-line.
- **Faltas e notas não vão para a agenda** compartilhada por link.
- **Você pode apagar tudo** da sua conta a qualquer momento, pelo próprio SIGAH.
- O SIGAH só consulta o SIGAA quando você pede, para não sobrecarregar o sistema da universidade.

---

## Como usar

O SIGAH está em **fase de testes**, com um grupo pequeno de pessoas. O acesso é **por convite**: quem administra o servidor manda um código, que vale uma vez só.

O **código-fonte ainda não é público**: o sistema está em testes, e eu quero revisar a segurança antes de abri-lo. Este repositório tem a apresentação, o tutorial e um resumo de como ele funciona por dentro.

O SIGAH **não substitui o SIGAA**. Para matrícula, documentos e qualquer coisa oficial, use o SIGAA.
