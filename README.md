Resumo do Projeto

Descrição: Projeto de exemplo com uma calculadora simples em Python e testes unitários para validar suas operações básicas.
Propósito: Demonstrar testes unitários, qualidade de código e como estruturar um pequeno projeto para aprendizado ou avaliação.
Estrutura

Arquivo: calculadora.py — Implementa funções matemáticas (ex.: soma, subtração, multiplicação, divisão) e validações mínimas.
Arquivo: test_calculadora.py — Testes unitários que verificam o comportamento das funções em calculadora.py.
Arquivo: README.md — Instruções do projeto, objetivo e como executar os testes.
Como Funciona

As funções em calculadora.py recebem argumentos numéricos e retornam o resultado da operação.
test_calculadora.py cria casos de teste para entradas válidas e cenários de erro (por exemplo, divisão por zero), garantindo regressões sejam detectadas cedo.
Como Executar os Testes

Instale dependências (se houver) e execute o framework de testes. Exemplos:
Executar com pytest:
pip install -r requirements.txt (se existir)
pytest -q
Ou com unittest:
python -m unittest discover -q
Benefícios / Quando Usar

Ideal para aprender TDD, CI simples e práticas de testes automatizados.
Serve como base para ampliar funcionalidades (ex.: histórico de operações, tratamento de erros mais robusto).
Próximos Passos Sugestivos

Adicionar testes de borda e casos com entradas inválidas.
Integrar com CI (GitHub Actions) para rodar testes em cada push.
Documentar API das funções em calculadora.py no README.md.

# Atividade – Geração de Casos de Teste com IA

## 1. Função escolhida

A função escolhida foi `potencia(a, b)`, responsável por calcular a potência de um número utilizando a expressão `a ** b`.

## 2. Prompt utilizado

Considere a função abaixo em Python:

```python
def potencia(a, b):
    return a ** b
```

Gere pelo menos 6 casos de teste para essa função, incluindo cenários normais e casos de borda. Para cada caso, informe a entrada, o resultado esperado e uma breve justificativa. Considere situações envolvendo valores positivos, negativos e zero.

## 3. Casos de teste gerados com auxílio de IA

A IA foi utilizada para sugerir cenários de teste que contemplassem situações comuns e casos de borda.

| Cenário                        | Entrada         | Resultado Esperado |
| ------------------------------ | --------------- | ------------------ |
| Potência com valores positivos | potencia(2, 3)  | 8                  |
| Expoente igual a zero          | potencia(5, 0)  | 1                  |
| Base igual a zero              | potencia(0, 5)  | 0                  |
| Expoente igual a um            | potencia(10, 1) | 10                 |
| Expoente negativo              | potencia(2, -1) | 0.5                |
| Base negativa                  | potencia(-2, 3) | -8                 |

## 4. Análise dos cenários

Os cenários sugeridos pela IA foram analisados e considerados adequados, pois abrangem tanto situações normais de uso quanto casos de borda. Os testes verificam comportamentos importantes da função, como o tratamento de expoentes nulos e negativos, além de bases negativas e iguais a zero.

## 5. Implementação dos testes

```python
def test_potencia(self):
    self.assertEqual(potencia(2, 3), 8)
    self.assertEqual(potencia(5, 0), 1)
    self.assertEqual(potencia(0, 5), 0)
    self.assertEqual(potencia(10, 1), 10)
    self.assertEqual(potencia(2, -1), 0.5)
    self.assertEqual(potencia(-2, 3), -8)
```

## 6. Execução dos testes

Os testes foram executados utilizando o framework `unittest` do Python. Todos os cenários foram aprovados com sucesso, indicando que a função atende ao comportamento esperado para os casos analisados.

## 7. Reflexão sobre o uso da IA

A utilização da Inteligência Artificial auxiliou na identificação de cenários de teste que poderiam não ser lembrados inicialmente, especialmente casos de borda. Entretanto, foi necessário revisar e validar cada cenário sugerido antes da implementação. Dessa forma, a IA atuou como ferramenta de apoio ao desenvolvimento, mas a análise crítica do programador continuou sendo essencial para garantir a qualidade dos testes.
