# Wiki do Sistema de Empacotamento de Pedidos

## Visão Geral
O Sistema de Empacotamento de Pedidos é uma aplicação que calcula a forma mais eficiente de empacotar produtos em caixas padrão, considerando as dimensões dos produtos e permitindo sua rotação para otimização do espaço. O sistema também inclui um mecanismo básico de autenticação JWT.

## Funcionalidades Principais
- Cálculo automático do empacotamento ótimo de produtos em caixas padrão
- Rotação e reposicionamento de produtos para melhor aproveitamento do espaço
- Suporte a múltiplos pedidos em uma única requisição
- Autenticação básica via JWT
- Documentação via Swagger UI
- Containerização com Docker

## Caixas Disponíveis
O sistema trabalha com três tipos de caixas padrão:

| Caixa   | Dimensões (Altura x Largura x Profundidade) |
|---------|---------------------------------------------|
| Caixa 1 | 30 x 40 x 80                                |
| Caixa 2 | 80 x 50 x 40                                |
| Caixa 3 | 50 x 80 x 60                                |

## Requisitos
- Docker (para execução via container)
- Ou Java 17+ (para execução direta)

## Instalação e Execução

### Via Docker
1. Construa a imagem Docker:
   ```bash
   docker build -t springboot-app .
   ```
2. Execute o container:
   ```bash
   docker run -p 8080:8080 springboot-app
   ```

### Diretamente com Java
1. Certifique-se de ter o Java 17+ instalado
2. Execute o arquivo JAR:
   ```bash
   java -jar nome-do-arquivo.jar
   ```

## Autenticação
O sistema possui um usuário padrão para demonstração:
- **Login:** admin
- **Senha:** 123

## Endpoints

### Autenticação
- `POST /api/auth/login` - Realiza login e retorna token JWT

### Empacotamento
- `POST /api/packing/calculate` - Recebe uma lista de pedidos e retorna o empacotamento calculado

## Exemplo de Uso

### Requisição de Empacotamento
```json
[
  {
    "pedido_id": 1,
    "produtos": [
      {"produto_id": "PS5", "dimensoes": {"altura": 40, "largura": 10, "comprimento": 25}},
      {"produto_id": "Volante", "dimensoes": {"altura": 40, "largura": 30, "comprimento": 30}}
    ]
  }
]
```

### Resposta do Empacotamento
```json
{
  "pedido_id": "1",
  "caixas": [
    {
      "produtos": [
        {
          "start": {"x": 0, "y": 0, "z": 0},
          "end": {"x": 30, "y": 40, "z": 30},
          "produto_id": "Volante"
        },
        {
          "start": {"x": 0, "y": 40, "z": 0},
          "end": {"x": 10, "y": 80, "z": 25},
          "produto_id": "PS5"
        }
      ],
      "caixa_id": "Caixa 2"
    }
  ]
}
```

## Documentação API
A documentação completa da API está disponível via Swagger UI após iniciar a aplicação:
[http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

## Algoritmo de Empacotamento
O sistema utiliza um algoritmo de empacotamento tridimensional que:
1. Ordena os produtos por volume (maior para menor)
2. Tenta encaixar cada produto nas caixas disponíveis, considerando todas as rotações possíveis
3. Seleciona a caixa que melhor aproveita o espaço disponível
4. Para pedidos com produtos que não cabem em nenhuma caixa, retorna lista vazia de caixas

## Casos Especiais
- Se um produto não couber em nenhuma das caixas disponíveis, o pedido será retornado com `"caixas": []`
- Produtos podem ser rotacionados em qualquer eixo para melhor aproveitamento do espaço

## Contribuição
Para contribuir com o projeto, siga os passos:
1. Faça um fork do repositório
2. Crie uma branch para sua feature (`git checkout -b feature/awesome-feature`)
3. Commit suas mudanças (`git commit -am 'Add some awesome feature'`)
4. Push para a branch (`git push origin feature/awesome-feature`)
5. Abra um Pull Request

## Licença
[MIT](https://choosealicense.com/licenses/mit/)