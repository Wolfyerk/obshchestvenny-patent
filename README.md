# Общественный патент — фиксация зашифрованного файла

В репозитории находится публичный зашифрованный контейнер 7z с исходным ZIP. Исходный ZIP помещён внутрь без изменения байтов. Контейнер использует AES-256 и шифрование заголовка; пароль и список файлов в репозитории отсутствуют.

Содержимое репозитория:

- obshchestvenny-patent-archive.7z — зашифрованный контейнер.
- SHA256SUMS.txt и SHA512SUMS.txt — контрольные суммы контейнера.
- archive-sha512.tsr — ответ RFC 3161 от DigiCert на SHA-512 хеш контейнера.
- timestamp-info.txt — время метки в UTC и сведения о проверке.
- Сертификаты DigiCert — данные для независимой проверки подписи метки.

Для проверки SHA-512 в PowerShell:

    Get-FileHash .\obshchestvenny-patent-archive.7z -Algorithm SHA512

Для проверки метки при установленном OpenSSL:

    openssl ts -verify -data obshchestvenny-patent-archive.7z -in archive-sha512.tsr -CAfile DigiCertTrustedRootG4.pem -untrusted DigiCertTrustedG4TimeStampingRSA4096SHA2562025CA1.pem

Метка времени связывает указанный хеш с моментом времени; она сама по себе не подтверждает авторство, юридическое депонирование или публичное раскрытие содержимого. Пароль передаётся отдельно и в репозитории не хранится.
