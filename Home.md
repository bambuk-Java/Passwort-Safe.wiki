# Konzept PasswordSafe

## Überblick
Der PasswordSafe ist ein Projekt, das sich auf die sichere Verwaltung von Passwörtern konzentriert. Es kombiniert moderne Verschlüsselungstechniken mit einem benutzerfreundlichen Interface, um maximale Sicherheit zu gewährleisten.

## Hauptfunktionen
1. **Benutzerregistrierung**:  
   Benutzer registrieren sich mit einer E-Mail und einem Passwort. Das Passwort wird mittels Argon2 gehasht und ein Salt wird in der Datenbank gespeichert.

2. **Verschlüsselung und Zero-Trust**:  
   - RSA-Schlüsselpaare werden verwendet, um eine sichere Kommunikation zwischen Frontend und Backend zu ermöglichen.
   - Der gesamte Passworttresor wird im Frontend verschlüsselt, bevor die Daten an das Backend gesendet werden (Zero-Trust-Prinzip).

3. **Passwortentitäten**:  
   Jede gespeicherte Entität enthält:
   - **URL**
   - **Benutzername/E-Mail**
   - **Passwort**
   - **Notiz**  
   Der gesamte Tresor wird als verschlüsselter Cyphertext gespeichert.

4. **Anmeldung**:  
   - Nach Eingabe der E-Mail wird der Salt aus der Datenbank geholt.
   - Das eingegebene Passwort wird gehasht und mit dem gespeicherten Hash verglichen. Bei Übereinstimmung erfolgt der Login.

---

## Frontend

### **Komponentenstruktur**
Die Navigation erfolgt mit `react-router-dom`:
```javascript
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/register" element={<Register />} />
  <Route path="/login" element={<Login />} />
</Routes>

## Datenverschlüsselung

```
async function encryptData(key, data) {
  const iv = crypto.getRandomValues(new Uint8Array(12));
  const encodedData = new TextEncoder().encode(data);

  const ciphertext = await crypto.subtle.encrypt(
    { name: "AES-GCM", iv },
    key,
    encodedData
  );

  return {
    ciphertext: btoa(String.fromCharCode(...new Uint8Array(ciphertext))),
    iv: btoa(String.fromCharCode(...iv)),
  };
}
```

## Benutzerregistrierung

```
async function handleRegister(event) {
  event.preventDefault();

  const salt = crypto.getRandomValues(new Uint8Array(16));
  const { encodedHash } = await hashPassword(password);

  await fetch("http://localhost:8080/register", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      email,
      passwordHash: encodedHash,
      salt: btoa(String.fromCharCode(...salt)),
    }),
  });
}
```

## Benutzerregistrierung

```
async function handleRegister(event) {
  event.preventDefault();

  const salt = crypto.getRandomValues(new Uint8Array(16));
  const { encodedHash } = await hashPassword(password);

  await fetch("http://localhost:8080/register", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      email,
      passwordHash: encodedHash,
      salt: btoa(String.fromCharCode(...salt)),
    }),
  });
}
```

---

## Backend

## RSA-Schlüsselmanagement

```
function generateRSAKeys() {
  const { publicKey, privateKey } = crypto.generateKeyPairSync('rsa', {
    modulusLength: 2048,
    publicKeyEncoding: { type: 'spki', format: 'pem' },
    privateKeyEncoding: { type: 'pkcs8', format: 'pem' },
  });

  fs.writeFileSync('publicKey.pem', publicKey);
  fs.writeFileSync('privateKey.pem', privateKey);
}
```

## Speichern verschlüsselter Daten

```
app.post("/safe", async (req, res) => {
  const { email, ciphertext, iv } = req.body;

  const user = db.users.find((user) => user.email === email);
  user.data = { ciphertext, iv };

  await writeDB(db);
  res.send({ message: "Passwort-Safe erfolgreich aktualisiert." });
});
```

## Sicherer Datenaustausch

```
function decryptAndVerify({ encryptedData, signature }) {
  const verifier = crypto.createVerify('SHA256');
  verifier.update(encryptedData);

  if (!verifier.verify(frontendKey, Buffer.from(signature, 'base64'))) {
    throw new Error('Signaturprüfung fehlgeschlagen!');
  }

  return crypto.privateDecrypt(
    {
      key: privateKey,
      padding: crypto.constants.RSA_PKCS1_OAEP_PADDING,
      oaepHash: 'sha256',
    },
    Buffer.from(encryptedData, 'base64')
  ).toString('utf8');
}
```