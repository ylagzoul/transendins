
===> إنشاء NestJS Project

+ cd services
+ npx @nestjs/cli new auth-service --package-manager npm
+ cd auth-service


===> 2. تثبيت Packages
==> Prisma + PostgreSQL:

+ npm install @prisma/client@7 @prisma/adapter-pg@7 pg dotenv
+ npm install -D prisma@7 @types/pg

==> Authentication + Validation:

+ npm install @nestjs/jwt @nestjs/passport passport passport-jwt argon2
+ npm install class-validator class-transformer
+ npm install -D @types/passport-jwt

===> إعداد Prisma

+ npx prisma init --datasource-provider postgresql --output ../src/generated/prisma

===> إعداد Database

+ DATABASE_URL="postgresql://USER:PASSWORD@localhost:5433/auth_db?schema=public"
+ JWT_SECRET="replace-with-a-long-random-secret"


===> 5. إنشاء Module وController وService

+ npx nest g module auth
+ npx nest g controller auth --no-spec
+ npx nest g service auth --no-spec

==> إنشاء Prisma Service:

+ npx nest g module prisma
+ npx nest g service prisma --no-spec

===> 6. إنشاء Database Tables
==> من بعد تشغيل PostgreSQL:

+ npx prisma format
+ npx prisma validate
+ npx prisma migrate dev --name init
+ npx prisma generate

===> 7. تشغيل NestJS

+ npm run start:dev



+ npm i bcryptjs
+ npm i @types/bcryptjs -D
+ npm i @nestjs/jwt
+ npm i @nestjs/config