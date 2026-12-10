# Modelos de site | Darlan Hora

Sites modelo para apresentar a clientes, feitos em HTML e CSS puros, sem dependências.

- `index.html`: página inicial com os modelos
- `personal-trainer/`: modelo para personal trainer
- `nutricionista/`: modelo para nutricionista
- `dentista/`: modelo para clínica odontológica
- `pet-shop/`: modelo para pet shop com banho e tosa
- `salao-de-beleza/`: modelo para salão de beleza e loja de cosméticos
- `pizzaria/`: modelo para pizzaria e delivery
- `academia/`: modelo para academia de musculação

Nomes, endereços, telefones, depoimentos, preços e registros profissionais são fictícios, para serem trocados pelos dados de cada cliente.

Os botões de WhatsApp usam o número fictício `5571900000000`. Para trocar, edite a linha `var NUM='5571900000000';` no fim de cada `index.html`.

## Publicar no GitHub Pages

Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`. O site fica em `https://darlanhora.github.io/<nome-do-repositorio>/`.

## Trocar as cores

As cores principais estão em variáveis no topo de cada `index.html`:

```css
:root{--accent:#D4FF3A;}
```
