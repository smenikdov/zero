## Алгоритмы

### RSA
TODO

### EdDSA (Ed25519)
TODO

## GPG

### Алгоритм асимметричного шифрования
Отправитель:
1. GPG генерирует случайный сеансовый ключ (Session Key).
2. Этим ключом симметрично шифруется содержимое файла.
3. Сеансовый ключ шифруется открытым ключом получателя.
4. Зашифрованный файл и зашифрованный сеансовый ключ объединяются в один пакет.
Получатель:
1. Использует свой закрытый ключ.
2. Восстанавливает сеансовый ключ.
3. Расшифровывает содержимое файла.

### Вывод списка
*Key ID* — короткий идентификатор ключа
*Fingerprint* — криптографический отпечаток ключа

Путь к файлу: /home/user/.gnupg/pubring.kbx. Это путь к файлу связки открытых
ключей (keyring). GPG автоматически читает все открытые ключи из этого файла.
pubring означает "public key ring" (связка открытых ключей), а .kbx — это
формат базы данных, используемый современными версиями GnuPG.

[ultimate]: уровень доверия. Для вашего собственного ключа это обычно ultimate
(абсолютное доверие). Для чужих ключей здесь могут быть unknown, full и другие
значения.

<you@example.com>: это тот самый почтовый адрес (Email). Он используется для
идентификации ключа и поиска

(Fingerprint): в некоторых версиях вывода под строкой pub отображается длинная
строка символов — это отпечаток ключа. Это уникальный "отпечаток" ключа,
используемый для точной проверки личности.

pub — открытй мастер-ключ
sec —  закрытый мастер-ключ
sub — открытый подчинённый ключ
ssb — закрытый подчинённый ключ
uid — идентификационная информация


### Команды

*Управление ключами*
gpg [-K|--list-secret-keys]
gpg [-k|--list-keys]

gpg --delete-keys
gpg --delete-secret-keys
gpg --delete-secret-and-public-keys

gpg --change-passphrase

*Экспорт/импорт ключей*
gpg [-a|--armor] --export alice@example.com > public.asc
gpg [-a|--armor] --export-secret-keys alice@example.com > private.asc
gpg --import public.asc
gpg --import private.asc

*Асимметричное шифрование*
gpg --generate-key
gpg [--full-gen-key|--full-generate-key]
gpg [-e|--encrypt] [-r|--recipient] alice@example.com doc.txt
gpg [-d|--decrypt] doc.txt.gpg

*Симметричное шифрование*
gpg [-c|--symmetric] doc.txt
gpg [-d|--decrypt] doc.txt.gpg

*Цифровая подпись*
gpg [-s|--sign] document.txt
gpg [-b|--detach-sign] document.txt
gpg --verify document.txt.sig document.txt
gpg --sign --encrypt --recipient alice@example.com document.txt

## ASCII armored output
По умолчанию GPG создаёт бинарные файлы. Их неудобно копировать в письма,
мессенджеры или документы, так как они содержат нечитаемые символы. С флагом
--armor GPG упаковывает те же самые данные в «броню» (armor) — текст, состоящий
из символов ASCII.

Для этого используется Base64-подобное кодирование с дополнительными
заголовками и контрольной суммой.

Можно использовать при экспорте и подписании


## AGE

### Команды
    -e, --encrypt               Encrypt the input to the output. Default if omitted.
    -d, --decrypt               Decrypt the input to the output.
    -o, --output OUTPUT         Write the result to the file at path OUTPUT.
    -a, --armor                 Encrypt to a PEM encoded format.
    -p, --passphrase            Encrypt with a passphrase.
    -r, --recipient RECIPIENT   Encrypt to the specified RECIPIENT. Can be repeated.
    -R, --recipients-file PATH  Encrypt to recipients listed at PATH. Can be repeated.
    -i, --identity PATH         Use the identity file at PATH. Can be repeated.

