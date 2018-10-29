Заменяем стандартную функцию mail в битрикс на PHPMailer

Функцию желательно вынести в отдельный файл и подключить в init.php

```php
<?php

use PHPMailer\PHPMailer\PHPMailer;

if (!function_exists('custom_mail')) {
    /**
     * Функция для отправки email через SMTP
     * @param $to
     * @param $subject
     * @param $message
     * @param $additional_headers
     * @param $additional_parameters
     * @return bool
     */
    function custom_mail($to, $subject, $message, $additional_headers, $additional_parameters)
    {
        $to = str_replace(' ', '', $to);
        $mail = new PHPMailer;
        $mail->CharSet = 'UTF-8';
        $address = explode(',', $to);
        foreach ($address as $addr) {
            $mail->addAddress($addr);
        }

        // Просматриваем заголовки на предмет аттачей
        $headers = explode("\n", $additional_headers);

        // Определить аттачи легко - передается сепаратор таким вот образом
        $attachHeader = 'Content-Type: multipart/mixed; boundary=';

        foreach ($headers as $h) {

            // Если есть заголовок с ограничиителем
            if (stripos($h, $attachHeader) === 0) {

                // Вытаскиваем значение сепаратора
                $bndr = substr($h, strlen($attachHeader));
                $bndr = trim($bndr, '"');

                // И дублируем его же, но в свойство phpMailer.
                $mail->ContentType = 'multipart/mixed; boundary="' . $bndr . '"';

                // I know its dirty hack
                break;
            } else {

                $arrr = explode(":", $h);
                if ($arrr[0] == 'Reply-To') {
                    $mail->addReplyTo($arrr[1], MAILER_FROM_NAME);
                }
                if ($arrr[0] == 'CC') {
                    $mail->addCC($arrr[1]);
                }
                if ($arrr[0] == 'BCC') {
                    $mail->addBCC($arrr[1]);
                }
            }
        }

        if (strpos($additional_headers, "Content-Type: text/html") !== false) {
            $mail->isHTML(true); // Set email format to HTML
        }

        $mail->Subject = $subject;
        $mail->Body = $message;

        if (defined('MAILER_HOST')) {
            $mail->isSMTP();
            $mail->SMTPDebug = 0; // enables SMTP debug information (for testing)
            $mail->Host = MAILER_HOST;
            $mail->SMTPAuth = true; // enable SMTP authentication
            $mail->Username = MAILER_OTVET_LOGIN;
            $mail->Password = MAILER_OTVET_PASSWORD;
            $mail->From = MAILER_OTVET_LOGIN;
            $mail->FromName = MAILER_FROM_NAME;
            $mail->SMTPSecure = 'ssl'; // "tls" or "ssl"
            $mail->Port = MAILER_PORT;

            //HACK: Dirty hack! if ssl not configured at hosting
            $mail->SMTPOptions = [
                'ssl' => [
                    'verify_peer' => false, // по умолчанию true, но на некоторых серверах не работает
                    'verify_peer_name' => false,
                    'allow_self_signed' => true
                ],
            ];
        }
        if (!$mail->send()) {
            \AddMessage2Log('Mailer Error: ' . $mail->ErrorInfo);
            return false;
        }
        return true;
    }
}
```