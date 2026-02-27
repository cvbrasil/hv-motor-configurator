**Prompt:**
"Atue como um Engenheiro de Software Sênior especialista em Clean Architecture e SOLID. Sua tarefa é desenvolver o núcleo (Core) de uma API REST para validação de configuração de Motores de Alta Tensão (> 1000 kW).

**1. Stack Tecnológica:**
*   Linguagem: **Python com FastAPI**
*   Arquitetura: Clean Architecture (Separe Entidades, Casos de Uso e Controllers).
*   Testes: 100% de cobertura nas regras de negócio.

**2. Contrato de Dados (API Contract):**
A API deve receber um POST no endpoint `/api/validate` com o seguinte JSON estrito:
```json
{
  "power_kw": int,       // Mínimo 1000
  "voltage_kv": float,   // Enum: 2.3, 4.16, 6.6, 13.8
  "poles": int,          // Enum: 2, 4, 6, 8, 10, 12
  "cooling_method": str, // Enum: "IC411", "IC01", "IC81W", "IC611"
  "mounting": str        // Enum: "B3", "V1"
}
```
E deve retornar:
```json
{
  "is_valid": boolean,
  "errors": ["Lista de strings com mensagens de erro, se houver"],
  "warnings": ["Lista de avisos técnicos, se houver"],
  "specs": { "estimated_weight_kg": float }
}
```

**3. Regras de Engenharia (Business Rules) - OBRIGATÓRIO:**
Implemente as seguintes validações usando o padrão **Specification Pattern** ou **Chain of Responsibility** (evite IFs aninhados na controller):
*   **Regra de Tensão:** Se `voltage_kv` > 6.6, ENTÃO `power_kw` deve ser >= 2000. (Erro: "Tensões acima de 6.6kV requerem potência mínima de 2000kW").
*   **Regra Térmica:** Se `power_kw` > 5000, ENTÃO `cooling_method` NÃO pode ser "IC411" (Auto-ventilado). (Erro: "Motores acima de 5000kW exigem refrigeração forçada ou trocador de calor").
*   **Regra Mecânica:** Se `poles` == 2 E `power_kw` > 3000, emitir um **Aviso** (Warning): "Recomendado uso de mancais de deslizamento (Sleeve Bearings)".
*   **Cálculo de Massa (Estimativa):** `estimated_weight_kg` = (`power_kw` * 1.5) + (500 se `voltage_kv` > 6.6 senão 0).

**4. Entregáveis:**
*   Código completo da API.
*   Arquivo de Testes Unitários cobrindo todos os cenários de sucesso e falha das regras acima."