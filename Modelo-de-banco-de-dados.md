```mermaid

erDiagram
    direction TB

    Escalas {
        integer id PK ""  
        integer equipeId FK ""  
        date dataInicial  ""  
        date dataFinal  ""  
        datetime criadoEm  ""  
        datetime atualizadoEm  ""  
        boolean isActive  ""  
    }
    MembroEscala {
        integer userId PK,FK ""  
        integer escalaId PK,FK ""  
    }
    Turnos {
        integer id PK ""  
        string label  ""  
    }
    Horarios {
        integer id PK ""  
        integer escalaId FK ""  
        time horarioInicio  ""  
        time horarioFim  ""  
        integer turnoId FK ""  
        float horasNoturnas  ""  
    }
    EscalaItens {
        integer id PK ""  
        integer escalaId FK ""  
        date data  ""  
        integer horarioId FK ""  
        integer membroEquipeId FK ""  
    }
    Usuarios {
        integer id PK "usuário pode ser membro de uma equipe ao mesmo tempo que é um gerente"  
        varchar nome  ""  
        varchar sobrenome  ""  
        varchar email  ""  
    }

    Equipes {
        integer id PK "referencia um usuário (Gerente) e a tabela associada"  
        varchar nome  ""  
        integer gerente FK "Id do usuário"  
    }
    MembroEquipe {
        integer userId PK,FK "id do usuário"  
        integer equipeId PK,FK "id da equipe"  
        integer preferenciaTurno FK "relacionado a um usuário e uma equipe"  
    }

    Usuarios||--o|Equipes:"gerente"
    Usuarios||--o|MembroEquipe:"userId"
    Equipes||--o|MembroEquipe:"equipeId"
    Turnos||--o|MembroEquipe:"preferenciaTurno"
    Equipes||--o|Escalas:"equipeId"
    Escalas||--o|MembroEscala:"escalaId"
    Usuarios||--o|MembroEscala:"userId"
    Escalas||--o|Horarios:"escalaId"
    Turnos||--o|Horarios:"turnoId"
    Escalas||--o|EscalaItens:"escalaId"
    Horarios||--o|EscalaItens:"horarioId"
    Usuarios||--o|EscalaItens:"membroEquipeId"
