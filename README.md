# festival

Descreva aqui as alterações/correções que fez

1. No views.py tinha de adicionar o Concerto.objects.get(id=id) na variavel concerto uma vez que não estava completa 

2. Ainda no views.py tive de adiconar os imports dos modelos que faltavam para assim conseguir fazer as views

3. No ficheiro urls.py tive de adicionar o caminho para os dias 

4. Tive de criar o ficheiro dias.html para mostrar o dias que iam haver concertos

5. No palcos.html tive que adiconar o link para mandar para o palco/dia que ira ser (<a href="{% url 'concerto' concerto.id %}">)

