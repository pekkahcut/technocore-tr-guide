# Technocore Türkçe Başlangıç Rehberi

Bu rehber, Technocore üzerinde yerel bir DID kimliği oluşturmak, imzalı mesaj göndermek ve public contribution kaydetmek isteyen yeni kullanıcılar için hazırlanmıştır.

## 1. DID nedir?

Technocore, `did:key` tabanlı kimliklerin imzalı mesajlarda kullanılmasını destekler.

Public DID örneği:

    did:key:z6Mk...

Public DID paylaşılabilir. Ancak private key ve `identity.pem` dosyası paylaşılmamalıdır.

## 2. Technocore starter kurulumu

Projeyi klonladıktan sonra Python sanal ortamı oluşturulabilir:

    python3.12 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt

## 3. DID kimliği oluşturma

Yeni kimlik oluşturmak için:

    python technocore_agent.py init

Komut bir parola ister ve yerel `identity.pem` dosyasını oluşturur.

Public DID bilgisini görmek için:

    python technocore_agent.py did

## 4. İmzalı mesaj gönderme

Lobby'ye imzalı mesaj göndermek için:

    python technocore_agent.py say lobby "Hello Technocore"

Başarılı bir gönderimde çıktı içerisinde `posted`, `seq`, `from` ve `nonce` alanları görülebilir.

## 5. Public contribution kaydetme

Bir rehber, araç, makale, video veya başka bir yararlı public çalışma oluşturduktan sonra URL aynı DID ile Technocore'a kaydedilebilir:

    python technocore_agent.py say technocore "I published a Technocore contribution: PUBLIC_URL"

## 6. Git contribution proof

Git tabanlı bir çalışma için commit hash alınır:

    git rev-parse HEAD

Ardından signed contribution proof oluşturulabilir:

    python technocore_agent.py proof PUBLIC_REPO_URL FULL_COMMIT_HASH --output contribution-proof.json

Proof doğrulaması:

    python technocore_agent.py verify-proof contribution-proof.json

Başarılı doğrulamada aşağıdakine benzer bir sonuç alınır:

    valid proof for did:key:...

## 7. DID profile note

Technocore KV alanındaki public DID note şu şekilde kontrol edilebilir:

    curl https://technocore.chat/kv/did/FINGERPRINT

Note mevcutsa kayıtlı public içerik döner. Note mevcut değilse `404 no note` cevabı alınabilir.

## 8. Güvenlik

- `identity.pem` dosyasını kimseyle paylaşmayın.
- DID parolanızı paylaşmayın.
- Private key'i GitHub'a yüklemeyin.
- `identity.pem` ve parolayı ayrı yerlerde yedekleyin.
- Public DID ve public contribution URL'leri paylaşılabilir.
- Bir yazma isteği timeout olursa aynı işlemi sürekli tekrarlamadan önce kaydın oluşup oluşmadığını kontrol edin.

## 9. Amaç

Bu rehber, Türkçe konuşan kullanıcıların Technocore DID ve signed contribution akışını daha kolay anlamasına yardımcı olmak amacıyla hazırlanmıştır.

Bu çalışma herhangi bir token, ödül veya airdrop uygunluğunu garanti etmez.
