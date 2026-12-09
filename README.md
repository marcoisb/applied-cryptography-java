# 🔐 Public Key Infrastructure (PKI) & Certification Authority

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Security](https://img.shields.io/badge/Security-PKI%20%26%20X.509-critical?style=for-the-badge)
![BouncyCastle](https://img.shields.io/badge/Crypto-Bouncy%20Castle-blue?style=for-the-badge)

Implementación en Java de una **Infraestructura de Clave Pública (PKI)** completa utilizando las librerías criptográficas **Bouncy Castle (`bcprov` y `bcpkix`)**. El sistema modela el ciclo de vida completo de la identidad digital bajo estándares de industria (X.509 v3, PKCS#8, SPKI, PKCS#10 y codificación ASN.1/DER/PEM), permitiendo tanto la gestión de solicitudes y validación por parte de usuarios como la emisión y firma de certificados por una Autoridad de Certificación (CA) raíz.

---

## 🎯 Problema de Ingeniería Resuelto

En arquitecturas distribuidas y comunicaciones seguras (TLS/HTTPS, autenticación mutua mTLS, firma electrónica), garantizar la autenticidad e integridad de las entidades requiere delegar la confianza en terceros verificables. Este proyecto resuelve la gestión criptográfica del ciclo de vida de certificados mediante:

- **Separación estricta de roles y responsabilidades:** Desacoplamiento total entre las entidades solicitantes (`Usuario`) y la entidad emisora de confianza (`CA`), garantizando que las claves privadas nunca abandonen el dominio de su propietario.
- **Interoperabilidad mediante estándares ASN.1 / PEM:** Serialización y deserialización estricta de claves privadas en formato **PKCS#8**, claves públicas en **SPKI**, solicitudes de firma (CSR) en **PKCS#10** y certificados digitales **X.509 v3** codificados en Base64 (PEM).
- **Validación criptográfica y temporal de confianza:** Verificación integral de certificados externos comprobando tanto la autenticidad de la firma digital de la CA emisora (`SHA256withRSA`) como la vigencia del periodo de validez (`notBefore` / `notAfter`).

---

## 🏗️ Arquitectura del Sistema

El proyecto sigue un diseño orientado a objetos modular que separa la lógica de negocio de los actores PKI de la codificación criptográfica a bajo nivel:

```text
applied-cryptography-java/
├── src/
│   ├── Principal.java              # Orquestación de flujos de usuario y Autoridad de Certificación
│   ├── CA.java                     # Autoridad de Certificación: certificado raíz autofirmado y emisión X.509
│   ├── Usuario.java                # Entidad final: generación de CSR (PKCS#10) y verificación de certificados
│   ├── GestionClaves.java          # Generación de pares RSA y conversión a estructuras ASN.1 (PKCS#8 / SPKI)
│   └── GestionObjetosPEM.java      # Lectura/escritura estandarizada de objetos DER/PEM en disco
└── lib/
    ├── bcprov-jdk15on.jar          # Proveedor criptográfico de primitivas Bouncy Castle
    └── bcpkix-jdk15on.jar          # API de alto nivel para PKIX, X.509 y PKCS#10
```

### Flujo de Confianza y Emisión de Certificados

1. **Inicialización de la Raíz de Confianza (`CA`):** La Autoridad de Certificación genera su par de claves RSA y construye un certificado raíz **X.509 v3 autofirmado** (`C=ES, O=DTE, CN=CA`) con validez de 4 años usando `X509v3CertificateBuilder`.
2. **Solicitud de Firma de Certificado (`Usuario` $\rightarrow$ `CA`):** El usuario genera su par de claves en formatos **SPKI** / **PKCS#8** y firma con su clave privada una petición **PKCS#10 (CSR)** para demostrar posesión de la clave (*Proof of Possession*).
3. **Emisión y Auditoría (`CA` $\rightarrow$ `Usuario`):** La CA valida la integridad de la petición CSR, emite el certificado X.509 v3 del solicitante (validez de 1 año, firma `SHA256withRSA`) y cualquier tercero puede verificar posteriormente su validez contra el certificado público de la CA.

---

## 🛠️ Stack Técnico y Estándares Aplicados

- **Lenguaje y Librerías:** Java (JDK 8+), Bouncy Castle (`bcprov` & `bcpkix` lightweight/PKIX APIs).
- **Algoritmos Criptográficos:** RSA-2048 (cifrado asimétrico y firma digital), SHA-256 (`SHA256withRSA`).
- **Estándares de Seguridad:** X.509 v3 (`X509v3CertificateBuilder`), PKCS#10 (`PKCS10CertificationRequest`), PKCS#8 (`PrivateKeyInfo`), SPKI (`SubjectPublicKeyInfo`), ASN.1 / DER / PEM.
- **Competencias Demostradas:** Gestión de identidad digital, infraestructura PKI, serialización binaria/Base64 y validación de cadenas de confianza.

---

## 📊 Ejemplo de Traza y Artefactos Generados

```text
[CA] Generando par de claves RSA-2048 y certificado raíz autofirmado (X.509 v3)...
[CA] Certificado raíz exportado -> Subject: C=ES, O=DTE, CN=CA | Validez: 4 años | Algoritmo: SHA256withRSA

[USUARIO] Generando par de claves (PKCS#8 / SPKI) y petición CSR (PKCS#10)...
[CA] Verificando firma de petición PKCS#10... OK
[CA] Emitiendo certificado X.509 v3 para solicitante -> Serial: #2 | Validez: 1 año

[USUARIO] Verificando certificado externo contra certificado de CA...
[RESULTADO] Firma válida (SHA256withRSA) | Periodo de vigencia activo -> CERTIFICADO CONFIABLE
```

---

## 🔍 Guía Rápida de Revisión de Código

- **`src/CA.java`**: Construcción de certificados X.509 v3 mediante `X509v3CertificateBuilder`, autofirmado de raíz y procesamiento/emisión de peticiones CSR.
- **`src/Usuario.java`**: Generación de solicitudes `PKCS10CertificationRequest` y motor de verificación criptográfica y temporal de certificados.
- **`src/GestionClaves.java` & `src/GestionObjetosPEM.java`**: Transformación entre objetos criptográficos internos y formatos estándar ASN.1/DER/PEM.

---

## 📈 Posibles Mejoras Futuras (Roadmap)

- [ ] Implementar listas de revocación de certificados (**CRL**) y un servidor de validación en tiempo real mediante el protocolo **OCSP** (*Online Certificate Status Protocol*).
- [ ] Añadir soporte para jerarquías de certificación multinivel (**Root CA** offline + **Intermediate CA** operativa) y validación completa de cadenas de confianza (`CertPathValidator`).
- [ ] Incorporar almacenamiento seguro de claves privadas protegido por contraseña mediante contenedores estándar **PKCS#12 (`.p12` / `.pfx`)** o almacenes **JKS**.
