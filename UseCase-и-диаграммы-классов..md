'''mermaid
classDiagram
    class ManagerFormss {
        -AuthRegForm* curr_auth
        -passwordrecoveryform* recovery_password
        -MainWindow* main_window
        -RegistrationForm* registrationForm
        +showRegistrationForm()
        +showAuthForm()
    }

    class AuthRegForm {
        -Ui::AuthRegForm* ui
        +auth_ok(QString)
        +switchToMainWindow()
        +switchToRegistrationForm()
        +recovery_ok()
        +on_pushButtonAuth_clicked()
    }

    class RegistrationForm {
        -Ui::RegistrationForm* ui
        +switchToAuthForm()
        +on_pushButtonCreateAccount_clicked()
    }

    class passwordrecoveryform {
        -Ui::passwordrecoveryform* ui
        +slot_show()
        +on_pushButtonSave_clicked()
    }

    class MainWindow {
        -Ui::MainWindow* ui
        +sendToServer(QString, double, double, int)
        +displaySolution(QString)
        +on_pushButtonSolve_clicked()
    }

    class Solution {
        -Ui::Solution* ui
        +setSolution(QString)
    }

    class NetworkClient {
        -QTcpSocket* socket
        +authenticate(QString, QString) bool
        +registerUser(QString, QString, QString) bool
        +sendToServer(QString, double, double, int) bool
        +onReadyRead()
    }

    ManagerFormss --> AuthRegForm : Управляет
    ManagerFormss --> RegistrationForm : Управляет
    ManagerFormss --> passwordrecoveryform : Управляет
    ManagerFormss --> MainWindow : Связь с главным окном
    AuthRegForm --> NetworkClient : Запрос авторизации
    RegistrationForm --> NetworkClient : Запрос регистрации
    passwordrecoveryform --> NetworkClient : Восстановление пароля
    MainWindow --> NetworkClient : Отправка уравнения
    MainWindow --> Solution : Отображение результата
'''