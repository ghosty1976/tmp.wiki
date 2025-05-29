```mermaid
classDiagram
    class NetworkClient {
        -QTcpSocket* socket
        +authenticate(QString, QString) bool
        +registerUser(QString, QString, QString) bool
    }
    class MainWindow {
        +sendToServer(QString, double, double, int)
    }
    MainWindow --> NetworkClient : Отправка данных
```