# Regras de Negócio - Plantão Fácil

## 1. Turnos
### Regra:
O sistema deve permitir a configuração dos turnos de plantão em dois formatos:
- **12x60**: O profissional trabalha 12 horas e folga 60 horas.
- **12x36**: O profissional trabalha 12 horas e folga 36 horas.

### Validação:
- O gestor deve escolher a configuração dos turnos na criação da escala.

---

## 2. Escalas de Plantão
### Regra:
A escala de plantão deve ser configurada para incluir os turnos diurnos (7h às 19h) e noturnos (19h às 7h).

### Validação:
- Os horários dos plantões não podem se sobrepor.
- Deve garantir que todos os turnos estejam cobertos de acordo com o número mínimo de profissionais necessários.

---

## 3. Trocas de Plantão
### Regra:
Somente profissionais da mesma categoria podem realizar trocas de plantão:
- Enfermeiro ↔ Enfermeiro
- Técnico ↔ Técnico

### Limitação:
- Cada profissional pode realizar no máximo 5 trocas de plantão por período (ex: mensal).

### Validação:
- O sistema deve garantir que as trocas não resultem em períodos consecutivos de trabalho superiores a 24 horas.

---

## 4. Horas Extras
### Regra:
Cada profissional pode realizar até 5 plantões extras por período.

### Limitação:
- Plantões extras não podem ultrapassar as 24h consecutivas de trabalho.

### Validação:
- O sistema deve verificar se a carga horária total (incluindo plantões extras) não excede 24 horas consecutivas.

---

## 5. Controle de Faltas
### Regra:
Apenas o gestor pode marcar faltas no sistema.

### Validação:
- O sistema deve garantir que somente o gestor tenha permissão para registrar faltas dos profissionais.

---

## 6. Fluxo de Solicitações de Trocas ou Plantões Extras
### Regra:
1. O profissional solicita troca ou plantão extra.
2. Outro profissional aceita a solicitação.
3. O gestor aprova a troca ou plantão extra para que seja validado.

### Validação:
- O sistema deve garantir que todas as trocas ou plantões extras passem pela aprovação do gestor antes de se tornarem efetivos.

---

## 7. Controle de Doenças e Ausências
### Regra:
O sistema deve emitir alertas para o gestor quando houver menos profissionais do que o mínimo necessário para cobrir a escala, considerando faltas ou ausências por doença.

### Exceção:
- Plantões extras não devem ser considerados na contagem de profissionais ativos para este controle.

---

## 8. Férias
### Regra:
O sistema deve gerenciar as férias dos profissionais, considerando tanto as férias tiradas quanto as férias vendidas.

### Limitação:
- Durante o período de férias, os profissionais podem ser ativados ou desativados para garantir que a escala seja cumprida de forma eficiente.

### Validação:
- O sistema deve garantir que os profissionais desativados devido às férias não apareçam nas escalas de plantão.

---

## 9. Perfis de Acesso

### Gestor:
- O gestor pode cadastrar todos os profissionais no sistema e gerenciar suas escalas.
- O gestor tem permissão para aprovar trocas de plantão e horas extras.
- Somente o gestor pode registrar faltas e desativar ou ativar profissionais em férias.

### Usuário (Profissional):
- O profissional pode visualizar sua escala de plantão.
- O profissional pode solicitar trocas de plantão e horas extras, mas a solicitação deve ser aprovada pelo gestor para ser efetivada.

---

## 10. Banco de Horas e Folgas
### Regra:
O sistema poderá futuramente incluir um controle de folgas vinculadas ao banco de horas, permitindo que o profissional tire folgas com base no saldo de horas acumuladas.
