### ⚙️ Para rodar o projeto:

1° Baixe as dependências, são elas: **Docker** e **editor de código**.

2° Clone o projeto em sua máquina.

3° Para inicializar o projeto é necessário rodar o comando:
```bash
docker compose watch ou docker compose build
```
4° A cada fase de testes é necessário reiniciar o container do docker.
Para isso basta rodar o comando:
```bash
docker compose restart
```
Na raíz do projeto há o docker-compose.yml onde é possível ver/alterar os parâmetros do docker.

🎨 Para alterar o frontend:

As pastas do frontend estão organizadas dentro de “frontend” e em seguida “src”.
Cada componente reutilizável (como o calendário e o header e a chamada da api (url de conexão)) estão nesta pasta, a fim de evitar retrabalho em outras partes do código.
Já as páginas em si estão na pasta “pages”, onde poderá ser visto cada arquivo juntamente com seu respectivo css.

Para atualizar ou adicionar páginas/componentes é necessário apenas entrar no seu arquivo principal e observar as rotas dos componentes, onde será feita a alteração.
Para novas páginas não se pode esquecer de adicionar a rota na página principal:

<Route path="/login" element={<Calendar />} />


⚙️ Para alterar o backend:

O backend se encontra nas pastas “backend/app” e é feito em Python, utilizando a biblioteca FastAPI, que facilita a conexão com o banco de dados e a criação de rotas acessíveis.

Na página principal:
Para acrescentar rotas:

app.include_router(users.router)

A conexão com o banco é feita por:

Base.metadata.create_all(bind=engine)

Em database.py:
é onde a conexão com o banco de dados é realizada.

DATABASE_URL = os.getenv(....)
é onde se encontra a string de conexão com o banco de dados, alterá-la muda a localização do banco (para modificá-la tenha em vista que o banco precisa estar ativo e visível na rede).
A função:
def get_db():
é uma função nativa do SQLAlchemy, para abrir e fechar conexão com o banco de dados.

O schema fica na pasta schemas e deve apresentar a base dos dados recebidos pelo front e que serão processados no back, por exemplo:
class AusentesCreate(BaseModel):
    nome: str
    cpf: str
    …


Nos models estão o modelo do banco de dados que serão processados pelo banco (modelo do banco de dados):

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    email = Column(String(255), unique=True, nullable=False)
    password = Column(String(255), nullable=False)
    …

Em routes estão presentes as rotas de cada modelo e nela deve-se ter a rota pelo APIRouter do FastAPI e cada rota deve conter seus métodos do CRUD, como no exemplo abaixo:
router = APIRouter(prefix="/escaladodia", tags=["Escala do Dia"])

@router.get("/{data}")
def get_escala_do_dia…

🗃️ Banco de dados

O banco de dados utilizado é o PostgreSQL, onde a conexão é feita através do backend e instalado a partir da configuração do docker.
O modelo do banco se segue abaixo:

```mermaid
erDiagram
    USERS {
        int id PK
        string email
        string password
        string crm
        string cpf
        string nome_completo
        string cargo
    }

    ESCALA {
        int id PK
        string DataEscala
        string Horario
        string Nome FK
        string Cargo FK
    }

    AUSENTES {
        int id PK
        string ausente
        string nome FK
        string cpf FK
        date data
        string horario
        string cargo FK
    }

    USERS ||--o{ ESCALA : "tem"
    USERS ||--o{ AUSENTES : "tem"















