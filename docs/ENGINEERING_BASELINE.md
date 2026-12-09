# Baseline de engenharia: UCU v2

> Documento de referência baseado no material público atual. As descrições não equivalem a validação independente.

## Identificação e maturidade
- **Projeto:** UCU v2
- **Maturidade observada:** Demonstrações técnicas
- **Responsável:** Impulso Digital Soluções em IA
- **Repositório:** https://github.com/felipetjmg1-bit/ucu-crystal-control-unit-v2

## Escopo verificável
Conjunto de demonstrações separadas: API/conector Python com blockchain em memória simulada, exemplos BMS em C++/Rust e documentos conceituais de hardware. Não há conexão real com rede Drex/Aurora ou hardware comprovada.

## Arquitetura observável
Python; C++; Rust; componentes desacoplados e simulações.

## Reprodução e uso
Consulte o [README](../README.md). Se o repositório for documental, a reprodução consiste em revisar fontes e artefatos; não inventar comandos de execução.

## Plano mínimo de validação
Testar cada demo isoladamente; compilar firmware com toolchain indicada; validar API; etiquetar armazenamento em memória como simulado; definir integração somente com testes de hardware.

## Segurança, privacidade e limites
Não conectar a baterias reais sem revisão elétrica/segurança; blockchain em memória não oferece imutabilidade distribuída.

## Critérios de maturação
- [ ] Requisitos e escopo documentados.
- [ ] Procedimento de reprodução documentado.
- [ ] Testes/ensaios adequados ao tipo de projeto executados.
- [ ] Evidências, fontes e limitações registradas.
- [ ] Dependências, licenças e riscos revisados.
- [ ] Changelog e versão atualizados.

## Manutenção
Atualizar este baseline quando o conteúdo mudar. Distinguir **hipótese**, **proposta**, **simulação**, **implementação**, **teste** e **validação externa**.
