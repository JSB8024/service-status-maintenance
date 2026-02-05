# Service Status Maintenance

## 📖 Scopo
Script PHP per verificare lo stato di un servizio. Utile per monitoraggio base e test di disponibilità.

## ✅ Prerequisiti
- PHP 7.4 o superiore
- Terminale/Command line

## 🚀 Come eseguirlo

### Sintassi base
```bash
php status.php [nome-servizio]
```

### Esempi

**Senza argomenti (usa 'demo' come default):**
```bash
php status.php
```
Output: `Servizio demo: pronto`

**Con nome servizio specifico:**
```bash
php status.php api
```
Output: `Servizio api: pronto`

**Altro esempio:**
```bash
php status.php database
```
Output: `Servizio database: pronto`

## 📊 Output Atteso
Lo script restituisce sempre una stringa nel formato:
```
Servizio [nome]: pronto
```