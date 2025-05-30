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

## Exemplo de Uso

### Requisição de Empacotamento 1
```json
[
    {
        "pedido_id": 1,
        "produtos": [
            {
                "produto_id": "PS5",
                "dimensoes": {
                    "altura": 40,
                    "largura": 10,
                    "comprimento": 25
                }
            },
            {
                "produto_id": "Volante",
                "dimensoes": {
                    "altura": 40,
                    "largura": 30,
                    "comprimento": 30
                }
            }
        ]
    }
]
```

### Resposta do Empacotamento 1
```json
[
    {
        "pedido_id": "1",
        "caixas": [
            {
                "produtos": [
                    {
                        "start": {
                            "x": 0,
                            "y": 0,
                            "z": 0
                        },
                        "end": {
                            "x": 30,
                            "y": 40,
                            "z": 30
                        },
                        "produto_id": "Volante"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 40,
                            "z": 0
                        },
                        "end": {
                            "x": 10,
                            "y": 80,
                            "z": 25
                        },
                        "produto_id": "PS5"
                    }
                ],
                "caixa_id": "Caixa 2"
            }
        ]
    }
]
```

### Visualização da Resposta 1
![image](https://github.com/user-attachments/assets/9dffdfaa-a2fe-4a56-980c-66188544d3ad)

### Requisição de Empacotamento 2
```json
[
    {
        "pedido_id": 2,
        "produtos": [
            {
                "produto_id": "Joystick",
                "dimensoes": {
                    "altura": 15,
                    "largura": 20,
                    "comprimento": 10
                }
            },
            {
                "produto_id": "Fifa 24",
                "dimensoes": {
                    "altura": 10,
                    "largura": 30,
                    "comprimento": 10
                }
            },
            {
                "produto_id": "Call of Duty",
                "dimensoes": {
                    "altura": 30,
                    "largura": 15,
                    "comprimento": 10
                }
            }
        ]
    }
]
```
### Resposta do Empacotamento 2
```json
[
    {
        "pedido_id": "2",
        "caixas": [
            {
                "produtos": [
                    {
                        "start": {
                            "x": 0,
                            "y": 0,
                            "z": 0
                        },
                        "end": {
                            "x": 15,
                            "y": 30,
                            "z": 10
                        },
                        "produto_id": "Call of Duty"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 0,
                            "z": 10
                        },
                        "end": {
                            "x": 20,
                            "y": 15,
                            "z": 20
                        },
                        "produto_id": "Joystick"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 0,
                            "z": 20
                        },
                        "end": {
                            "x": 30,
                            "y": 10,
                            "z": 30
                        },
                        "produto_id": "Fifa 24"
                    }
                ],
                "caixa_id": "Caixa 1"
            }
        ]
    }
]
```
### Visualização da Resposta 2
![Screenshot 2025-05-29 215350](https://github.com/user-attachments/assets/fe39a2cb-b478-4afc-a1b6-7b02171770c6)

### Requisição de Empacotamento 3
```json
[
    {
        "pedido_id": 6,
        "produtos": [
            {
                "produto_id": "Webcam",
                "dimensoes": {
                    "altura": 7,
                    "largura": 10,
                    "comprimento": 5
                }
            },
            {
                "produto_id": "Microfone",
                "dimensoes": {
                    "altura": 25,
                    "largura": 10,
                    "comprimento": 10
                }
            },
            {
                "produto_id": "Monitor",
                "dimensoes": {
                    "altura": 50,
                    "largura": 60,
                    "comprimento": 20
                }
            },
            {
                "produto_id": "Notebook",
                "dimensoes": {
                    "altura": 2,
                    "largura": 35,
                    "comprimento": 25
                }
            }
        ]
    }
]
```
### Resposta do Empacotamento 3
```json
[
    {
        "pedido_id": "6",
        "caixas": [
            {
                "produtos": [
                    {
                        "start": {
                            "x": 0,
                            "y": 0,
                            "z": 0
                        },
                        "end": {
                            "x": 60,
                            "y": 50,
                            "z": 20
                        },
                        "produto_id": "Monitor"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 0,
                            "z": 20
                        },
                        "end": {
                            "x": 10,
                            "y": 25,
                            "z": 30
                        },
                        "produto_id": "Microfone"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 0,
                            "z": 30
                        },
                        "end": {
                            "x": 35,
                            "y": 2,
                            "z": 55
                        },
                        "produto_id": "Notebook"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 0,
                            "z": 55
                        },
                        "end": {
                            "x": 10,
                            "y": 7,
                            "z": 60
                        },
                        "produto_id": "Webcam"
                    }
                ],
                "caixa_id": "Caixa 3"
            }
        ]
    }
]
```
### Visualização da Resposta 3
![Screenshot 2025-05-29 215659](https://github.com/user-attachments/assets/9277474f-a868-4aaa-9298-55385f8c5cf7)

### Requisição de Empacotamento 4
```json
[
    {
        "pedido_id": 11,
        "produtos": [
            {
                "produto_id": "Controle Xbox",
                "dimensoes": {
                    "altura": 10,
                    "largura": 15,
                    "comprimento": 10
                }
            },
            {
                "produto_id": "Carregador",
                "dimensoes": {
                    "altura": 3,
                    "largura": 8,
                    "comprimento": 8
                }
            },
            {
                "produto_id": "Microfone",
                "dimensoes": {
                    "altura": 25,
                    "largura": 10,
                    "comprimento": 10
                }
            },
            {
                "produto_id": "Notebook",
                "dimensoes": {
                    "altura": 2,
                    "largura": 35,
                    "comprimento": 25
                }
            },
            {
                "produto_id": "PS5",
                "dimensoes": {
                    "altura": 40,
                    "largura": 10,
                    "comprimento": 25
                }
            },
            {
                "produto_id": "Volante",
                "dimensoes": {
                    "altura": 40,
                    "largura": 30,
                    "comprimento": 30
                }
            },
            {
                "produto_id": "Webcam",
                "dimensoes": {
                    "altura": 7,
                    "largura": 10,
                    "comprimento": 5
                }
            },
            {
                "produto_id": "Monitor",
                "dimensoes": {
                    "altura": 50,
                    "largura": 60,
                    "comprimento": 20
                }
            }
        ]
    }
]
```
### Resposta do Empacotamento 4
```json
[
    {
        "pedido_id": "11",
        "caixas": [
            {
                "produtos": [
                    {
                        "start": {
                            "x": 0,
                            "y": 0,
                            "z": 0
                        },
                        "end": {
                            "x": 60,
                            "y": 50,
                            "z": 20
                        },
                        "produto_id": "Monitor"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 0,
                            "z": 20
                        },
                        "end": {
                            "x": 30,
                            "y": 40,
                            "z": 50
                        },
                        "produto_id": "Volante"
                    },
                    {
                        "start": {
                            "x": 30,
                            "y": 0,
                            "z": 20
                        },
                        "end": {
                            "x": 40,
                            "y": 40,
                            "z": 45
                        },
                        "produto_id": "PS5"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 0,
                            "z": 50
                        },
                        "end": {
                            "x": 10,
                            "y": 25,
                            "z": 60
                        },
                        "produto_id": "Microfone"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 40,
                            "z": 20
                        },
                        "end": {
                            "x": 35,
                            "y": 42,
                            "z": 45
                        },
                        "produto_id": "Notebook"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 25,
                            "z": 50
                        },
                        "end": {
                            "x": 15,
                            "y": 35,
                            "z": 60
                        },
                        "produto_id": "Controle Xbox"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 35,
                            "z": 50
                        },
                        "end": {
                            "x": 10,
                            "y": 42,
                            "z": 55
                        },
                        "produto_id": "Webcam"
                    },
                    {
                        "start": {
                            "x": 0,
                            "y": 42,
                            "z": 20
                        },
                        "end": {
                            "x": 8,
                            "y": 45,
                            "z": 28
                        },
                        "produto_id": "Carregador"
                    }
                ],
                "caixa_id": "Caixa 3"
            }
        ]
    }
]
```
### Visualização da Resposta 4
![Screenshot 2025-05-29 220421](https://github.com/user-attachments/assets/c539f7be-b3ff-45f6-b6b6-dd2bf02c817e)

### Requisição de Empacotamento 5
```json
[
    {
        "pedido_id": 11,
        "produtos": [
            {
                "produto_id": "Volante",
                "dimensoes": {
                    "altura": 40,
                    "largura": 30,
                    "comprimento": 30
                }
            },
            {
                "produto_id": "Volante",
                "dimensoes": {
                    "altura": 40,
                    "largura": 30,
                    "comprimento": 30
                }
            },
            {
                "produto_id": "Volante",
                "dimensoes": {
                    "altura": 40,
                    "largura": 30,
                    "comprimento": 30
                }
            },
            {
                "produto_id": "Volante",
                "dimensoes": {
                    "altura": 40,
                    "largura": 30,
                    "comprimento": 30
                }
            },
            {
                "produto_id": "Volante",
                "dimensoes": {
                    "altura": 40,
                    "largura": 30,
                    "comprimento": 30
                }
            },
            {
                "produto_id": "Volante",
                "dimensoes": {
                    "altura": 40,
                    "largura": 30,
                    "comprimento": 30
                }
            },
            {
                "produto_id": "Controle Xbox",
                "dimensoes": {
                    "altura": 10,
                    "largura": 15,
                    "comprimento": 10
                }
            },
            {
                "produto_id": "Carregador",
                "dimensoes": {
                    "altura": 3,
                    "largura": 8,
                    "comprimento": 8
                }
            },
            {
                "produto_id": "Webcam",
                "dimensoes": {
                    "altura": 7,
                    "largura": 10,
                    "comprimento": 5
                }
            }
        ]
    }
]
```
### Resposta do Empacotamento 5
```json
[
  {
    "pedido_id": "11",
    "caixas": [
      {
        "produtos": [
          {
            "start": {
              "x": 0,
              "y": 0,
              "z": 0
            },
            "end": {
              "x": 30,
              "y": 40,
              "z": 30
            },
            "produto_id": "Volante"
          },
          {
            "start": {
              "x": 0,
              "y": 40,
              "z": 0
            },
            "end": {
              "x": 30,
              "y": 80,
              "z": 30
            },
            "produto_id": "Volante"
          },
          {
            "start": {
              "x": 0,
              "y": 0,
              "z": 30
            },
            "end": {
              "x": 15,
              "y": 10,
              "z": 40
            },
            "produto_id": "Controle Xbox"
          },
          {
            "start": {
              "x": 0,
              "y": 10,
              "z": 30
            },
            "end": {
              "x": 10,
              "y": 17,
              "z": 35
            },
            "produto_id": "Webcam"
          },
          {
            "start": {
              "x": 0,
              "y": 17,
              "z": 30
            },
            "end": {
              "x": 8,
              "y": 20,
              "z": 38
            },
            "produto_id": "Carregador"
          }
        ],
        "caixa_id": "Caixa 2"
      },
      {
        "produtos": [
          {
            "start": {
              "x": 0,
              "y": 0,
              "z": 0
            },
            "end": {
              "x": 30,
              "y": 40,
              "z": 30
            },
            "produto_id": "Volante"
          },
          {
            "start": {
              "x": 0,
              "y": 40,
              "z": 0
            },
            "end": {
              "x": 30,
              "y": 80,
              "z": 30
            },
            "produto_id": "Volante"
          }
        ],
        "caixa_id": "Caixa 2"
      },
      {
        "produtos": [
          {
            "start": {
              "x": 0,
              "y": 0,
              "z": 0
            },
            "end": {
              "x": 30,
              "y": 40,
              "z": 30
            },
            "produto_id": "Volante"
          },
          {
            "start": {
              "x": 0,
              "y": 40,
              "z": 0
            },
            "end": {
              "x": 30,
              "y": 80,
              "z": 30
            },
            "produto_id": "Volante"
          }
        ],
        "caixa_id": "Caixa 2"
      }
    ]
  }
]
```
### Visualização da Resposta 5
![Screenshot 2025-05-29 220904](https://github.com/user-attachments/assets/83236933-19a2-493d-8ba0-da074976ce46)

## Documentação API
A documentação completa da API está disponível via Swagger UI após iniciar a aplicação:
[http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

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