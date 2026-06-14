# Cronologia e Biografias Bíblicas

Este repositório contém os dados biográficos, cronológicos e espaciais unificados do projeto **Papiros da Verdade**, estruturados em formato JSON para fácil integração, plotagem em mapas temporais e análise de grafos de relacionamento.

## 📚 Fontes e Referências

Este projeto atua como uma versão enriquecida e traduzida, tendo como uma de suas fontes de base originais e inspiração arquitetural o excelente projeto [interactive-bible-timeline (Dan-Kahle)](https://github.com/Dan-Kahle/interactive-bible-timeline). Nossa imensa gratidão a esse desenvolvedor pelo incrível trabalho de estruturação cronológica em língua inglesa, do qual o nosso repositório derivou e adaptou para a comunidade de língua portuguesa. Sinta-se encorajado a visitar e apoiar o repositório original!

## ⚠️ Nota Importante sobre as Traduções

Ressaltamos que grande parte das descrições biográficas em português (`name_pt`, `description_pt`, locais de nascimento e morte) foi processada através de tradução automatizada (Machine Translation) a partir do robusto material base em inglês. 
Devido à vasta escala de perfis históricos descritos, podem ocorrer imprecisões ou literalismos. Convidamos a comunidade a contribuir com correções textuais e exegéticas (via Pull Requests) para lapidar cada vez mais os perfis das personagens.

## 🚀 Como Utilizar

O arquivo principal é o `cronologia.json`. Ele foi exportado contendo um Array de objetos com as seguintes colunas solicitadas:
`person_id`, `name_pt`, `is_proper`, `gender`, `birth_year`, `death_year`, `birth_place`, `birth_place_pt`, `death_place`, `death_place_pt`, `description_pt` e `metadata`.

Basta carregá-lo em sua própria infraestrutura de banco de dados (ex: MongoDB) ou carregá-lo diretamente via Javascript nas suas aplicações de linha do tempo e grafos!
