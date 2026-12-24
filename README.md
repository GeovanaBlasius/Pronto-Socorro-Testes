# Pronto-Socorro · versões de teste

Rascunhos e variações do sistema de pronto-socorro, usados para experimentar melhorias. A versão entregue e completa está em [pronto-socorro](https://github.com/GeovanaBlasius/pronto-socorro).

![Java](https://img.shields.io/badge/Java-17%2B-orange)

## Contexto

Trabalho da disciplina **Programação Orientada a Objetos I** (Ciência da Computação, IFC Campus Rio do Sul). Mesmo sistema do repositório `pronto-socorro` (cadastro, triagem por pontuação e fila por prioridade), em duas variações.

## Conteúdo

| Pasta | O que é | Compila? |
|---|---|---|
| `ProntoSocorro/` | Cópia da versão entregue com um começo de refatoração: a triagem passou para dentro de `Triagem.classificar(Paciente)` lendo as respostas com `nextLine()` (não quebra se digitar letra), e foram criados o enum `ClassificacaoRisco` (Vermelho: emergência, Amarelo: urgente, Verde: pouco urgente, Azul: não urgente) e uma fila com `PriorityQueue` em `FilaDeAtendimento.java`. Esses dois ainda **não são usados** pelo `Main`. | Não: `FilaDeAtendimento.java` declara outra `public class FilaAtendimento`. Compila sem esse arquivo. |
| `SistemaDeProntoSocorro/` | Versão alternativa com a lógica centralizada em `SistemaAtendimento` (médicos, fila e histórico). Menu: inserir paciente, mostrar fila, mostrar médicos, simular atendimento e histórico geral. | Não: `Atendimento.java` é uma cópia antiga de `SistemaAtendimento` que chama um método inexistente. Compila sem esse arquivo. |

### Diferença para o `pronto-socorro`

| | `pronto-socorro` (entregue) | `testes/ProntoSocorro` | `testes/SistemaDeProntoSocorro` |
|---|---|---|---|
| Triagem | Perguntas no `Main`, `nextInt()` | Dentro de `Triagem`, `nextLine()` | Dentro de `Triagem` |
| Prioridade | Strings + `Map` | Strings (enum criado, não usado) | Strings |
| Organização | `Main` + classes de domínio | Igual | Fachada `SistemaAtendimento` |
| Estado | Completo, compila | Rascunho | Rascunho |

## Pré-requisitos

- JDK 17 ou superior (testado com JDK 21)

## Como rodar

Como os rascunhos têm um arquivo que quebra a compilação, é preciso deixá-lo de fora (bash/Git Bash):

```bash
# Variação 1
cd ProntoSocorro
javac -encoding UTF-8 -d out $(ls src/*.java | grep -v FilaDeAtendimento)
java -cp out Main

# Variação 2
cd SistemaDeProntoSocorro
javac -encoding UTF-8 -d out $(ls src/*.java | grep -v '/Atendimento.java')
java -cp out Main
```

## Estrutura

```
ProntoSocorro/src/            Main, Pessoa, Paciente, Medico, Triagem, FilaAtendimento,
                              Atendimento, DadosExemplo, ClassificacaoRisco, FilaDeAtendimento (rascunho)
SistemaDeProntoSocorro/src/   Main, SistemaAtendimento, Pessoa, Paciente, Medico, Triagem,
                              FilaAtendimento, Atendimento (rascunho antigo)
```

## Status

Rascunho, sem manutenção. As ideias boas daqui (triagem com `nextLine()`, enum de prioridade, `PriorityQueue`) podem ser levadas para o `pronto-socorro`, e este repositório arquivado.

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
