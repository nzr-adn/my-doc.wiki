## 📝 Requirement
* JDK  >= 17
* Maven >= 3.9
* Eclipse latest
* PostgreSQL >= 13
* DBEaver / PGAdmin ( Untuk Database Editor )

## 📝 Source
- Core Source : https://bitbucket.org/forca/idempiere-forca/
- Plugin Source : https://bitbucket.org/forca/plugins-erp
**Branch**
* Prod : release-12-port-prod
* Dev : release-12-port-dev-XXXX (Local Branch)
* QA/Testing : release-12-port

## 📝 Import Project
- Masuk folder core source, jalankan perintah di command prompt
`mvn verify -DskipTests` (Pastikan sudah didalam branch prod untuk verify.nya)

- Buka Eclipse -> Import -> Existing Projects into Workspace -> Select folder /idempiere/org.idempiere.parent -> Import semua project

## 📝 Set Target Platform
- Eclipse -> Window -> Preferences -> Plugi-in Development -> Target Platform -> Select /idempiere/org.idempiere.targetplatform/idempiere.target -> Set As Active Target Platform

## 📝 Development Plugin
- [[Table]]
- [[Model]]


