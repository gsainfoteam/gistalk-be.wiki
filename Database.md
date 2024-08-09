# Database Type

본 프로젝트는 database로 PostgreSQL([Link](https://www.postgresql.org/))을 사용한다.

# ERD

본 프로젝트의 database 구조를 알 수 있는 diagram인 ERD는 다음 링크에서 확인 할 수 있습니다. [Link](https://dbdocs.io/INFOTEAM%20GIST/Gistalk)  
위의 ERD는 DBdocs라는 tool을 이용하여 구축하였습니다. 이를 위해서, dbml이라는 형태의 파일이 필요한데, 이는 후술할 prisma.schema에서 자동으로 만들어주는 workflow를 사용하고 있습니다. (/.github/workflow/erd.yaml 참고)

# ORM

본 프로젝트에서는 Prisma라는 ORM을 사용합니다. [Link](https://www.prisma.io/)  
따라서 database와 관련된 파일은 /prisma 폴더에 저장되어 있습니다. migration files, dbml, prisma.schema가 있습니다.   
prisma.schema 파일이 바뀌면, 관련되어서 database에서 설정을 해야할 수 도 있으므로, 수정에 주의를 가해야합니다.