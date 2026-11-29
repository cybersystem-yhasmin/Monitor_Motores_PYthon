
# Sistema de Monitoramento de Motores Industriais

**Versão:** 1.0.0  
**Linguagem:** Python

## 1. Sobre o projeto

O sistema tem como objetivo monitorar motores industriais, analisando temperatura, corrente elétrica, vibração, rotação e potência.

*O programa utiliza dados simulados para identificar possíveis problemas no funcionamento dos motores.*

## 2. Funcionalidades

- Validar as leituras dos motores.
- Identificar valores fora dos limites.
- Gerar alertas de funcionamento.
- Calcular médias e estatísticas.
- Exibir os resultados no terminal.

## 3. Parâmetros e limites operacionais

| Parâmetro | Unidade | Limite |
|---|---|---|
| Temperatura | °C | Máximo 80,0 |
| Corrente | A | Máximo 18,5 |
| Vibração | mm/s | Máximo 4,5 |
| Rotação | RPM | 1400 a 1800 |
| Potência | kW | Sem limite definido |

**Observação:** a potência é utilizada apenas no cálculo das estatísticas.

## 4. Análise do código

### Trecho 1 — Configuração

Define o nome do sistema, a versão, os limites operacionais e os dados dos quatro motores. Utiliza `datetime` para obter a data e a hora atuais.

### Trecho 2 — Validação

A função `validar_leitura()` verifica se os campos obrigatórios estão presentes, se existem valores nulos ou valores negativos de temperatura, corrente, vibração e rotação.

A função abaixo seleciona apenas as leituras válidas:

```python
def obter_leituras_validas(lista_motores):
    return [m for m in lista_motores if validar_leitura(m)]
```

### Trecho 3 — Alertas

A função `analisar_alertas()` compara os dados com os limites definidos e classifica os motores.

| Status | Quantidade de alertas |
|---|---|
| NORMAL | Nenhum |
| ATENCAO | Um |
| CRITICO | Dois ou mais |

### Trecho 4 — Estatísticas

A função `calcular_estatisticas()` calcula a temperatura média, corrente média, potência total e identifica o motor mais quente.

Utiliza comandos como `sum()`, `len()`, `max()` e `round()`.

### Trecho 5 — Exibição

A função `exibir_painel()` apresenta os dados, status, alertas e estatísticas no terminal utilizando `print()`.

## 5. Ordem de funcionamento

1. Carregar os dados dos motores.
2. Validar as leituras.
3. Verificar os limites operacionais.
4. Gerar alertas e classificar os motores.
5. Calcular as estatísticas.
6. Exibir os resultados.

## 6. Resultados esperados

| Motor | Setor | Status |
|---|---|---|
| MTR-01 | Estamparia | NORMAL |
| MTR-02 | Usinagem | CRITICO |
| MTR-03 | Bobinagem | ATENCAO |
| MTR-04 | Pintura | NORMAL |

O motor **MTR-02** apresenta superaquecimento, sobrecorrente e vibração elevada. Já o **MTR-03** apresenta apenas vibração elevada.

### Estatísticas gerais

- Total de motores: 4.
- Temperatura média: 72,58 °C.
- Corrente média: 15,7 A.
- Potência total: 31,5 kW.
- Motor mais quente: MTR-02.

## 7. Como executar

Salve o código como `monitoramento.py` e execute no terminal:

```bash
python monitoramento.py
```

Não é necessário instalar bibliotecas externas.

## 8. Lista de tarefas

- [x] Definir os limites operacionais.
- [x] Validar os dados.
- [x] Gerar alertas.
- [x] Calcular estatísticas.
- [x] Exibir os resultados.
- [ ] Criar uma interface gráfica.
- [ ] Integrar sensores reais.
- [ ] Melhorar o tratamento de erros.

## 9. Pontos de melhoria

O programa pode apresentar um erro `KeyError` caso nenhuma leitura seja válida. Também seria interessante melhorar a validação dos tipos de dados e da potência.


