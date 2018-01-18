# História
Teve seu primeiro commit em 20/09/2017 por Bárbara Almeida. O módulo foi criado para suprir a necessidade de se controlar robôs com duas rodas através do teclado. Foi pensado para rodar tanto com simulações como com robôs reais, por isso, este publica os valores em tópicos no ROS.

Posteriormente, fez-se necessário funcionar também com manetes de video-games objetivando melhor interação com o público durante feiras e amostras da Autobotz. Esta adaptação teve seu primeiro commit em 14/12/2017 por Victor Castro.

Atualmente (Janeiro de 2018) o módulo está concluído.

# Implementação
A linguagem utilizada é Python 2.7.
## Bibliotecas
* PyQt4: Interface gráfica e _input_ com teclado
* pygame: _Input_ com _joystick_ (manete de video-game USB)
* rospy: Integração com ROS
* numpy: Processamento de _arrays_