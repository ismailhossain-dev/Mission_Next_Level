# node:20-alpine means apline jinish ta holo linux er ekti distribution and tar vitor node 20 install taktese
FROM node:20-alpine
# npm i and code run and command run and file run and website sobkichu ekane  takbe and run hobe
WORKDIR /app

#setup environment ekane amra container ke bole ditechi eta amr production environment and poyojoni jinish gola install koro jegola production e lagbe . and kono devDependencies install korbe na
ENV NODE_ENV=production

# amader present package.json file ta copy kortechi WORKDIR /app morde
COPY package*.json ./

#npm install korbo production er jonno and npm install use korle onek slow kaj kore and npm ci onek fast kaj kore 
RUN npm ci --only=production

# All website code copy korbo and first . mane holo present folder copy korbe and second . mane holo presnet folder er morde ja kichu ache ta copy korbe

COPY . .

#eta kono kichu kore na just developer ke bujaitechi amader website ta 5000 chole
EXPOSE 5000

# node and inde.js ja ja command take segola ekane run korbe and eta run hole ekto application kaj complete hower por
CMD [ "node", "index.js" ]