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
- `POST /api/package` - Recebe uma lista de pedidos e retorna o empacotamento calculado

## Documentação API
A documentação completa da API está disponível via Swagger UI após iniciar a aplicação:
[http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

## Exemplos Completos
Para visualizar todos os exemplos de empacotamento com imagens 3D, acesse:
[Ver Exemplos Detalhados](/exemplos)

## Algoritmo de Empacotamento
O sistema implementa um algoritmo de empacotamento tridimensional baseado em First-Fit Decreasing (FFD) com otimizações espaciais. O processo opera da seguinte forma:
1. Pré-processamento:
    - Calcula o volume de cada produto (altura × largura × profundidade)
    - Ordena os produtos em ordem decrescente de volume (maior para menor)
    - Ordena as caixas disponíveis por volume crescente (menor para maior)
2. Fase de Empacotamento:
    - Para cada produto, testa todas as 6 rotações possíveis (permutações das dimensões)
    - Verifica o posicionamento usando um sistema de coordenadas 3D que:
        - Mapeia o espaço ocupado na caixa atual
        - Detecta colisões com produtos já posicionados
    - Se encontrar espaço livre sem colisões, fixa o produto nessa posição e rotação
    - Caso contrário, desloca o produto nas três dimensões até encontrar espaço válido
3. Seleção de Caixa:
    - Tenta primeiro a menor caixa disponível que possa conter o maior produto
    - Se esgotarem as posições possíveis, testa a próxima caixa maior
    - Para produtos que excedem todas as caixas, marca como "não empacotável"
4. Saída
    - Retorna as coordenadas exatas (start/end) de cada produto em sua caixa
    - Para itens não empacotáveis, retorna array vazio de caixas