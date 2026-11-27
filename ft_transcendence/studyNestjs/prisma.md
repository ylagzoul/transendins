+ npx prisma
+ npx prisma init



+ npm install -D prisma@7
+ npm install @prisma/client@7 @prisma/adapter-pg@7 pg dotenv
+ npm install -D @types/pg
+ npx prisma init --datasource-provider postgresql
+ brew install --cask docker
+ brew install --cask docker-desktop
+ brew install docker-compose
+ 





+ npx prisma studio
+ npx prisma migrate dev --name init


==>what is Prisma Generate?
==> what is Prisma Client?
==> what is Prisma servier?
==> what is 
==> what is 


npx prisma migrate dev --name add_default_avatar
npx prisma generate





cd services/auth-service-youssef
npx prisma migrate reset
npx prisma migrate dev --name add_default_profile_images
npx prisma generate
cd ../profile-service
npx prisma generate
mv prisma/migrations prisma/migrations_backup