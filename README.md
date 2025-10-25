# aplicativo-de-filmes
## Este é um projeto Java que implementa um CRUD (Create, Read, Update, Delete) simples para gerenciar uma lista de filmes favoritos. Ele utiliza MongoDB Atlas para persistência de dados e Redis como camada de cache para otimizar a listagem de filmes.

# 🚀 Tecnologias Utilizadas
Java : Linguagem principal do projeto.

MongoDB Atlas: Banco de dados NoSQL para persistência dos dados dos filmes.

Redis: Banco de dados In-Memory para caching da lista completa de filmes.

Driver MongoDB Java: Para interagir com o MongoDB.

Jedis: Cliente Java para interagir com o Redis.

# ⚙️ Configuração e Pré-requisitos
Para rodar a aplicação, você precisará ter:

JDK (Java Development Kit) instalado.

Uma instância do MongoDB Atlas (ou local, ajustando a CONNECTION_STRING).

Uma instância do Redis (o código usa credenciais para uma instância remota do Redis Cloud).

# 💡 Como Funciona o Caching
A classe FilmeService implementa uma estratégia de "Cache-Aside" para a operação de listagem:

Listagem (listar()):

Verifica se a lista de filmes existe na chave filmes:lista do Redis.

Se sim (cache hit): Imprime que está carregando do Redis. (NOTA: No código atual, a desserialização do JSON não foi implementada, ele apenas retorna uma lista vazia, mas a intenção de caching está clara.)

Se não (cache miss): Carrega todos os filmes do MongoDB, armazena a representação String dessa lista no Redis e a retorna.

Escrita (Cadastrar, Atualizar, Deletar):

Após qualquer operação de escrita (que modifica o estado dos dados), a chave filmes:lista é invalidada (redis.del(CACHE_KEY)). Isso garante que a próxima solicitação de listagem buscará dados frescos do MongoDB

