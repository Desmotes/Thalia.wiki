#Database Backend

Thalia DB backend system has been changed from sqlite to mysql.

The following steps represent the overall procedure.

1. rake db:drop

2. Changed config/database.yml

3. GemFile Added mysql adapter

4. bundle install

5. git add Gemfile.lock

6. rake db:create

7. rake db:migrate
