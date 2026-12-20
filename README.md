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

## Sua senha e seus dados

- **A senha do SIGAA não é gravada** em lugar nenhum: nem em arquivo, nem em banco de dados, nem em log. Ela fica só na memória do servidor por algumas horas e depois é esquecida.
- **Os dados de cada pessoa ficam separados.** Ninguém vê as notas ou faltas de outra conta.
- **Faltas e notas não vão para a agenda** compartilhada por link.
- **Você pode apagar tudo** da sua conta a qualquer momento, pelo próprio SIGAH.
- O SIGAH só consulta o SIGAA quando você pede, para não sobrecarregar o sistema da universidade.

---

## Como usar

O SIGAH está em **fase de testes**, com um grupo pequeno de pessoas. O acesso é **por convite**: quem administra o servidor manda um código, que vale uma vez só.

O **código-fonte não é público**. Este repositório tem só a apresentação e o tutorial.

O SIGAH **não substitui o SIGAA**. Para matrícula, documentos e qualquer coisa oficial, use o SIGAA.
