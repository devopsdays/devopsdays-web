+++
Talk_date = ""
Talk_start_time = ""
Talk_end_time = ""
Title = "Construindo Exporters com Prometheus SDK"
Type = "talk"
Speakers = ["thiago-rodrigues"]
+++

Nem todo sistema vem com suporte a métricas pronto. Muitas vezes, as informações mais importantes para o seu time estão presas em APIs, pipelines de CI/CD, ferramentas internas ou sistemas legados sem nenhuma observabilidade nativa.

Nessa palestra, pretendo mostrar como podemos criar exporters customizados do zero usando o Prometheus SDK, disponível em grande parte das principais linguagens. Vamos passar por cada etapa: entender o modelo de pull do Prometheus, escolher o tipo certo de métrica para cada caso, definir boas convenções de nomenclatura e labels, e construir um exporter real expondo métricas customizadas de diferentes fontes, com visualização no Grafana.
