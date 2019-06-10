Sequelize ORM 설명
====

ORM의 종류는 여러가지가 있지만 Nodejs에서 가장 많이 사용되고 있는 ORM은 Sequelize다. 

Sequelize는 PostgreSQL, MySQL, MariaDB, SQLite, MSSQL을 지원하고 트랜잭션이나 relation, read replication등도 지원한다. 

복잡한 쿼리에 사용될 부분들에 대해서는 오픈된 이슈들이 꽤 있고 지금도 활발하게 pull request나 commit이 이뤄지고 있다. 그리고 가장 큰 특징은 Promise를 기본으로 동작한다는 것이다. Promise는 Promise/A+ 로 불리는 spec에 따라 정의된 비동기작업 제어방식이다. ES6에는 native로 Promise가 포함되었다.


http://docs.sequelizejs.com/


## 한글 튜토리얼

http://webframeworks.kr/tutorials/expressjs/expressjs_orm_one/

http://webframeworks.kr/tutorials/expressjs/expressjs_orm_two/

http://webframeworks.kr/tutorials/expressjs/expressjs_orm_three/

## 모델
Sequelize는 ORM 이므로, 모델이 생성되어 있어야 Sequelize 가 쿼리를 만들어낼 수 있습니다.

모델명은 기본적으로 **단수명사**를 사용합니다.

모델에서 사용하는 테이블명은 모델명의 **복수명사**를 사용합니다.

예) 모델명: resource, 테이블명: resources

예) 모델명: inventory, 테이블명: inventories

### 샘플 모델 만들어보기
db/operation/models/training/sample.js

```javascript
'use strict'

module.exports = (sequelize, DataTypes) => {
  let sample = sequelize.define('sample', {
    id: {
      allowNull: false,
      autoIncrement: true,
      primaryKey: true,
      type: DataTypes.INTEGER,
      comment: 'ID'
    },
    title: {
      type: DataTypes.STRING,
      comment: '제목'
    },
    description: {
      type: DataTypes.TEXT,
      comment: '내용'
    }
  },
  {
    comment: '샘플'
  })

  sample.associate = function (models) {

  }
  return sample
}
```

## Migration
모델에 필드가 추가/변경/삭제되거나, 모델이 추가되거나 삭제될 경우, 수동으로 DB의 형태를 변경할 수도 있지만,

이 과정을 migration 파일을 만들어 순차적으로 적용되도록 사용할 수도 있습니다.

이는 마이그레이션 과정에서, 데이터의 형태를 변경해야 하거나, 기타 다른 작업이 필요할 경우, 편리하게 사용할 수 있습니다.

마이그레이션 파일은 알파벳 순서대로 실행되므로, 나중에 추가된 마이그레이션은 앞에 숫자 등을 붙여 마지막에 실행될 수 있도록 해야 합니다.

또한 마이그레이션 파일은 프로덕션에서 한번 적용되면, 바꾸지 않는 것이 기본 원칙이고, 변경된 내용에 대해서는 별도의 마이그레이션 파일을 생성합니다.

migration 파일은 up/down 두개의 파트로 나누어져 있으며, up은 마이그레이션 적용시, down은 마이그레이션 적용 취소시 적용되어야 할 내용을 기술합니다. 


db/operation/migrations/14-traning-1-create.sample
```javascript
'use strict'

module.exports = {
  up: (queryInterface, Sequelize) => {
    return queryInterface.createTable('samples', {
      id: {
        allowNull: false,
        autoIncrement: true,
        primaryKey: true,
        type: Sequelize.INTEGER,
        comment: 'ID'
      },
      title: {
        type: Sequelize.STRING,
        comment: '제목'
      },
      description: {
        type: Sequelize.TEXT,
        comment: '내용'
      },
      createdAt: {
        allowNull: false,
        type: Sequelize.DATE
      },
      updatedAt: {
        allowNull: false,
        type: Sequelize.DATE
      }
    },
    {
      comment: '샘플'
    })
  },
  down: (queryInterface, Sequelize) => {
    return queryInterface.dropTable({ tableName: 'samples' }, { force: true })
  }
}
```

### migration 적용하기
```
$> sequelize db:migrate


Sequelize CLI [Node: 10.15.0, CLI: 4.1.1, ORM: 5.8.2]

Loaded configuration file "db/operation/config/config.json".
Using environment "development".
Executing (default): SELECT 1+1 AS result
Executing (default): SELECT table_name FROM information_schema.tables WHERE table_schema = 'public' AND table_type LIKE '%TABLE' AND table_name != 'spatial_ref_sys';
Executing (default): SELECT pk.constraint_type as "Constraint",c.column_name as "Field", c.column_default as "Default",c.is_nullable as "Null", (CASE WHEN c.udt_name = 'hstore' THEN c.udt_name ELSE c.data_type END) || (CASE WHEN c.character_maximum_length IS NOT NULL THEN '(' || c.character_maximum_length || ')' ELSE '' END) as "Type", (SELECT array_agg(e.enumlabel) FROM pg_catalog.pg_type t JOIN pg_catalog.pg_enum e ON t.oid=e.enumtypid WHERE t.typname=c.udt_name) AS "special", (SELECT pgd.description FROM pg_catalog.pg_statio_all_tables AS st INNER JOIN pg_catalog.pg_description pgd on (pgd.objoid=st.relid) WHERE c.ordinal_position=pgd.objsubid AND c.table_name=st.relname) AS "Comment" FROM information_schema.columns c LEFT JOIN (SELECT tc.table_schema, tc.table_name, cu.column_name, tc.constraint_type FROM information_schema.TABLE_CONSTRAINTS tc JOIN information_schema.KEY_COLUMN_USAGE  cu ON tc.table_schema=cu.table_schema and tc.table_name=cu.table_name and tc.constraint_name=cu.constraint_name and tc.constraint_type='PRIMARY KEY') pk ON pk.table_schema=c.table_schema AND pk.table_name=c.table_name AND pk.column_name=c.column_name WHERE c.table_name = 'SequelizeMeta' AND c.table_schema = 'public'
Executing (default): CREATE TABLE IF NOT EXISTS "SequelizeMeta" ("name" VARCHAR(255) NOT NULL UNIQUE , PRIMARY KEY ("name"));
Executing (default): SELECT i.relname AS name, ix.indisprimary AS primary, ix.indisunique AS unique, ix.indkey AS indkey, array_agg(a.attnum) as column_indexes, array_agg(a.attname) AS column_names, pg_get_indexdef(ix.indexrelid) AS definition FROM pg_class t, pg_class i, pg_index ix, pg_attribute a WHERE t.oid = ix.indrelid AND i.oid = ix.indexrelid AND a.attrelid = t.oid AND t.relkind = 'r' and t.relname = 'SequelizeMeta' GROUP BY i.relname, ix.indexrelid, ix.indisprimary, ix.indisunique, ix.indkey ORDER BY i.relname;
Executing (default): SELECT "name" FROM "SequelizeMeta" AS "SequelizeMeta" ORDER BY "SequelizeMeta"."name" ASC;
Executing (default): CREATE TABLE IF NOT EXISTS "SequelizeMeta" ("name" VARCHAR(255) NOT NULL UNIQUE , PRIMARY KEY ("name"));
Executing (default): SELECT i.relname AS name, ix.indisprimary AS primary, ix.indisunique AS unique, ix.indkey AS indkey, array_agg(a.attnum) as column_indexes, array_agg(a.attname) AS column_names, pg_get_indexdef(ix.indexrelid) AS definition FROM pg_class t, pg_class i, pg_index ix, pg_attribute a WHERE t.oid = ix.indrelid AND i.oid = ix.indexrelid AND a.attrelid = t.oid AND t.relkind = 'r' and t.relname = 'SequelizeMeta' GROUP BY i.relname, ix.indexrelid, ix.indisprimary, ix.indisunique, ix.indkey ORDER BY i.relname;
Executing (default): SELECT "name" FROM "SequelizeMeta" AS "SequelizeMeta" ORDER BY "SequelizeMeta"."name" ASC;
Executing (default): CREATE TABLE IF NOT EXISTS "SequelizeMeta" ("name" VARCHAR(255) NOT NULL UNIQUE , PRIMARY KEY ("name"));
Executing (default): SELECT i.relname AS name, ix.indisprimary AS primary, ix.indisunique AS unique, ix.indkey AS indkey, array_agg(a.attnum) as column_indexes, array_agg(a.attname) AS column_names, pg_get_indexdef(ix.indexrelid) AS definition FROM pg_class t, pg_class i, pg_index ix, pg_attribute a WHERE t.oid = ix.indrelid AND i.oid = ix.indexrelid AND a.attrelid = t.oid AND t.relkind = 'r' and t.relname = 'SequelizeMeta' GROUP BY i.relname, ix.indexrelid, ix.indisprimary, ix.indisunique, ix.indkey ORDER BY i.relname;
Executing (default): SELECT "name" FROM "SequelizeMeta" AS "SequelizeMeta" ORDER BY "SequelizeMeta"."name" ASC;
== 14-traning-1-create.sample: migrating =======
Executing (default): CREATE TABLE IF NOT EXISTS "samples" ("id"   SERIAL  , "title" VARCHAR(255) , "description" TEXT , "createdAt" TIMESTAMP WITH TIME ZONE NOT NULL, "updatedAt" TIMESTAMP WITH TIME ZONE NOT NULL, PRIMARY KEY ("id")); COMMENT ON TABLE "samples" IS '샘플'; COMMENT ON COLUMN "samples"."id" IS 'ID'; COMMENT ON COLUMN "samples"."title" IS '제목'; COMMENT ON COLUMN "samples"."description" IS '내용';
Executing (default): CREATE TABLE IF NOT EXISTS "SequelizeMeta" ("name" VARCHAR(255) NOT NULL UNIQUE , PRIMARY KEY ("name"));
Executing (default): SELECT i.relname AS name, ix.indisprimary AS primary, ix.indisunique AS unique, ix.indkey AS indkey, array_agg(a.attnum) as column_indexes, array_agg(a.attname) AS column_names, pg_get_indexdef(ix.indexrelid) AS definition FROM pg_class t, pg_class i, pg_index ix, pg_attribute a WHERE t.oid = ix.indrelid AND i.oid = ix.indexrelid AND a.attrelid = t.oid AND t.relkind = 'r' and t.relname = 'SequelizeMeta' GROUP BY i.relname, ix.indexrelid, ix.indisprimary, ix.indisunique, ix.indkey ORDER BY i.relname;
Executing (default): INSERT INTO "SequelizeMeta" ("name") VALUES ($1) RETURNING *;
== 14-traning-1-create.sample: migrated (0.052s)
```

### Migration 취소하기
```
$> sequelize db:migrate:undo
Sequelize CLI [Node: 10.15.0, CLI: 4.1.1, ORM: 5.8.2]

Loaded configuration file "db/operation/config/config.json".
Using environment "development".
Executing (default): SELECT 1+1 AS result
Executing (default): SELECT table_name FROM information_schema.tables WHERE table_schema = 'public' AND table_type LIKE '%TABLE' AND table_name != 'spatial_ref_sys';
Executing (default): SELECT pk.constraint_type as "Constraint",c.column_name as "Field", c.column_default as "Default",c.is_nullable as "Null", (CASE WHEN c.udt_name = 'hstore' THEN c.udt_name ELSE c.data_type END) || (CASE WHEN c.character_maximum_length IS NOT NULL THEN '(' || c.character_maximum_length || ')' ELSE '' END) as "Type", (SELECT array_agg(e.enumlabel) FROM pg_catalog.pg_type t JOIN pg_catalog.pg_enum e ON t.oid=e.enumtypid WHERE t.typname=c.udt_name) AS "special", (SELECT pgd.description FROM pg_catalog.pg_statio_all_tables AS st INNER JOIN pg_catalog.pg_description pgd on (pgd.objoid=st.relid) WHERE c.ordinal_position=pgd.objsubid AND c.table_name=st.relname) AS "Comment" FROM information_schema.columns c LEFT JOIN (SELECT tc.table_schema, tc.table_name, cu.column_name, tc.constraint_type FROM information_schema.TABLE_CONSTRAINTS tc JOIN information_schema.KEY_COLUMN_USAGE  cu ON tc.table_schema=cu.table_schema and tc.table_name=cu.table_name and tc.constraint_name=cu.constraint_name and tc.constraint_type='PRIMARY KEY') pk ON pk.table_schema=c.table_schema AND pk.table_name=c.table_name AND pk.column_name=c.column_name WHERE c.table_name = 'SequelizeMeta' AND c.table_schema = 'public'
Executing (default): CREATE TABLE IF NOT EXISTS "SequelizeMeta" ("name" VARCHAR(255) NOT NULL UNIQUE , PRIMARY KEY ("name"));
Executing (default): SELECT i.relname AS name, ix.indisprimary AS primary, ix.indisunique AS unique, ix.indkey AS indkey, array_agg(a.attnum) as column_indexes, array_agg(a.attname) AS column_names, pg_get_indexdef(ix.indexrelid) AS definition FROM pg_class t, pg_class i, pg_index ix, pg_attribute a WHERE t.oid = ix.indrelid AND i.oid = ix.indexrelid AND a.attrelid = t.oid AND t.relkind = 'r' and t.relname = 'SequelizeMeta' GROUP BY i.relname, ix.indexrelid, ix.indisprimary, ix.indisunique, ix.indkey ORDER BY i.relname;
Executing (default): SELECT "name" FROM "SequelizeMeta" AS "SequelizeMeta" ORDER BY "SequelizeMeta"."name" ASC;
Executing (default): CREATE TABLE IF NOT EXISTS "SequelizeMeta" ("name" VARCHAR(255) NOT NULL UNIQUE , PRIMARY KEY ("name"));
Executing (default): SELECT i.relname AS name, ix.indisprimary AS primary, ix.indisunique AS unique, ix.indkey AS indkey, array_agg(a.attnum) as column_indexes, array_agg(a.attname) AS column_names, pg_get_indexdef(ix.indexrelid) AS definition FROM pg_class t, pg_class i, pg_index ix, pg_attribute a WHERE t.oid = ix.indrelid AND i.oid = ix.indexrelid AND a.attrelid = t.oid AND t.relkind = 'r' and t.relname = 'SequelizeMeta' GROUP BY i.relname, ix.indexrelid, ix.indisprimary, ix.indisunique, ix.indkey ORDER BY i.relname;
Executing (default): SELECT "name" FROM "SequelizeMeta" AS "SequelizeMeta" ORDER BY "SequelizeMeta"."name" ASC;
Executing (default): CREATE TABLE IF NOT EXISTS "SequelizeMeta" ("name" VARCHAR(255) NOT NULL UNIQUE , PRIMARY KEY ("name"));
Executing (default): SELECT i.relname AS name, ix.indisprimary AS primary, ix.indisunique AS unique, ix.indkey AS indkey, array_agg(a.attnum) as column_indexes, array_agg(a.attname) AS column_names, pg_get_indexdef(ix.indexrelid) AS definition FROM pg_class t, pg_class i, pg_index ix, pg_attribute a WHERE t.oid = ix.indrelid AND i.oid = ix.indexrelid AND a.attrelid = t.oid AND t.relkind = 'r' and t.relname = 'SequelizeMeta' GROUP BY i.relname, ix.indexrelid, ix.indisprimary, ix.indisunique, ix.indkey ORDER BY i.relname;
Executing (default): SELECT "name" FROM "SequelizeMeta" AS "SequelizeMeta" ORDER BY "SequelizeMeta"."name" ASC;
Executing (default): CREATE TABLE IF NOT EXISTS "SequelizeMeta" ("name" VARCHAR(255) NOT NULL UNIQUE , PRIMARY KEY ("name"));
Executing (default): SELECT i.relname AS name, ix.indisprimary AS primary, ix.indisunique AS unique, ix.indkey AS indkey, array_agg(a.attnum) as column_indexes, array_agg(a.attname) AS column_names, pg_get_indexdef(ix.indexrelid) AS definition FROM pg_class t, pg_class i, pg_index ix, pg_attribute a WHERE t.oid = ix.indrelid AND i.oid = ix.indexrelid AND a.attrelid = t.oid AND t.relkind = 'r' and t.relname = 'SequelizeMeta' GROUP BY i.relname, ix.indexrelid, ix.indisprimary, ix.indisunique, ix.indkey ORDER BY i.relname;
Executing (default): SELECT "name" FROM "SequelizeMeta" AS "SequelizeMeta" ORDER BY "SequelizeMeta"."name" ASC;
== 14-traning-1-create.sample: reverting =======
Executing (default): DROP TABLE IF EXISTS "samples" CASCADE;
Executing (default): CREATE TABLE IF NOT EXISTS "SequelizeMeta" ("name" VARCHAR(255) NOT NULL UNIQUE , PRIMARY KEY ("name"));
Executing (default): SELECT i.relname AS name, ix.indisprimary AS primary, ix.indisunique AS unique, ix.indkey AS indkey, array_agg(a.attnum) as column_indexes, array_agg(a.attname) AS column_names, pg_get_indexdef(ix.indexrelid) AS definition FROM pg_class t, pg_class i, pg_index ix, pg_attribute a WHERE t.oid = ix.indrelid AND i.oid = ix.indexrelid AND a.attrelid = t.oid AND t.relkind = 'r' and t.relname = 'SequelizeMeta' GROUP BY i.relname, ix.indexrelid, ix.indisprimary, ix.indisunique, ix.indkey ORDER BY i.relname;
Executing (default): DELETE FROM "SequelizeMeta" WHERE "name" = '14-traning-1-create.sample.js'
== 14-traning-1-create.sample: reverted (0.019s)
```

## 사용 예제
### find 예제
sniffets/sampleFindQuery.js
```javascript
const DB = require('../db/operation/models')
// console.log(DB)
const Sample = DB['sample']

Sample.findAll().then(result => {
  console.warn(result)
})
```
```
$> node sniffets/sampleFindQuery.js
(node:8135) [SEQUELIZE0002] DeprecationWarning: The logging-option should be either a function or false. Default: console.log
Executing (default): SELECT "id", "title", "description", "createdAt", "updatedAt" FROM "samples" AS "sample";
[]
```

### Insert 예제
sniffets/sampleCreateQuery.js
```javascript
const DB = require('../db/operation/models')
// console.log(DB)
const Sample = DB['sample']

Sample.create({
  title: '제목1',
  description: '내용1'
}).then(record => {
  console.warn(record)
})
```
Sequelize는 만들어진 record의 instance를 리턴합니다.

instance 사용에 대해서는 Sequelize의 메뉴얼을 참고해주세요

데이터만 필요하다면

```javascript
  const onlyData = record.get({plain: true})
```
와 같은 방식으로 사용할 수 있습니다

```
(node:8247) [SEQUELIZE0002] DeprecationWarning: The logging-option should be either a function or false. Default: console.log
Executing (default): INSERT INTO "samples" ("id","title","description","createdAt","updatedAt") VALUES (DEFAULT,$1,$2,$3,$4) RETURNING *;
sample {
  dataValues:
   { id: 1,
     title: '제목1',
     description: '내용1',
     updatedAt: 2019-06-07T05:32:05.091Z,
     createdAt: 2019-06-07T05:32:05.091Z },
  _previousDataValues:
   { title: '제목1',
     description: '내용1',
     id: 1,
     createdAt: 2019-06-07T05:32:05.091Z,
     updatedAt: 2019-06-07T05:32:05.091Z },
  _changed:
   { title: false,
     description: false,
     id: false,
     createdAt: false,
     updatedAt: false },
  _modelOptions:
   { timestamps: true,
     validate: {},
     freezeTableName: false,
     underscored: false,
     paranoid: false,
     rejectOnEmpty: false,
     whereCollection: null,
     schema: null,
     schemaDelimiter: '',
     defaultScope: {},
     scopes: {},
     indexes: [],
     name: { plural: 'samples', singular: 'sample' },
     omitNull: false,
     comment: '샘플',
     sequelize:
      SequelizeViewsSupport {
        options: [Object],
        config: [Object],
        dialect: [PostgresDialect],
        queryInterface: [QueryInterface],
        models: [Object],
        modelManager: [ModelManager],
        connectionManager: [ConnectionManager],
        importCache: [Object],
        test: [Object] },
     hooks: {} },
  _options:
   { isNewRecord: true,
     _schema: null,
     _schemaDelimiter: '',
     attributes: undefined,
     include: undefined,
     raw: undefined,
     silent: undefined },
  isNewRecord: false }
```
### Update 예제
sniffets/sampleUpdateQuery.js
```javascript
const DB = require('../db/operation/models')
// console.log(DB)
const Sample = DB['sample']

Sample.update({
  title: '제목1 수정됨'
}, {
    where: {
      title: '제목1'
    }
  }).then(record => {
    console.warn(record)
  })
```
```
$> node sniffets/sampleUpdateQuery.js 
(node:8383) [SEQUELIZE0002] DeprecationWarning: The logging-option should be either a function or false. Default: console.log
Executing (default): UPDATE "samples" SET "title"=$1,"updatedAt"=$2 WHERE "title" = $3
[ 1 ]
```
Sequelize는 업데이트에 영항을 받은 record의 PK를 array 형태로 리턴합니다.

### Instance를 통한 업데이트 예제
```javascript
const DB = require('../db/operation/models')
// console.log(DB)
const Sample = DB['sample']

Sample.findOne({
  where: {
    title: '제목1'
  }
}).then(record => {
  record.title = '제목1 인스턴스를 통해 수정됨'
  return record.save()
}).then(record => {
  console.log(record)
})
```

```
$> node sniffets/sampleInstanceUpdateQuery.js 
(node:8608) [SEQUELIZE0002] DeprecationWarning: The logging-option should be either a function or false. Default: console.log
Executing (default): SELECT "id", "title", "description", "createdAt", "updatedAt" FROM "samples" AS "sample" WHERE "sample"."title" = '제목1' LIMIT 1;
Executing (default): UPDATE "samples" SET "title"=$1,"updatedAt"=$2 WHERE "id" = $3
sample {
  dataValues:
   { id: 2,
     title: '제목1 인스턴스를 통해 수정됨',
     description: '내용1',
     createdAt: 2019-06-07T05:41:26.020Z,
     updatedAt: 2019-06-07T05:41:33.980Z },
  _previousDataValues:
   { id: 2,
     title: '제목1 인스턴스를 통해 수정됨',
     description: '내용1',
     createdAt: 2019-06-07T05:41:26.020Z,
     updatedAt: 2019-06-07T05:41:33.980Z },
  _changed: { title: false, updatedAt: false },
  _modelOptions:
   { timestamps: true,
     validate: {},
     freezeTableName: false,
     underscored: false,
     paranoid: false,
     rejectOnEmpty: false,
     whereCollection: { title: '제목1' },
     schema: null,
     schemaDelimiter: '',
     defaultScope: {},
     scopes: {},
     indexes: [],
     name: { plural: 'samples', singular: 'sample' },
     omitNull: false,
     comment: '샘플',
     sequelize:
      SequelizeViewsSupport {
        options: [Object],
        config: [Object],
        dialect: [PostgresDialect],
        queryInterface: [QueryInterface],
        models: [Object],
        modelManager: [ModelManager],
        connectionManager: [ConnectionManager],
        importCache: [Object],
        test: [Object] },
     hooks: {} },
  _options:
   { isNewRecord: false,
     _schema: null,
     _schemaDelimiter: '',
     raw: true,
     attributes: [ 'id', 'title', 'description', 'createdAt', 'updatedAt' ] },
  isNewRecord: false }
```

### Delete 예제
sniffets/sampleDeleteQuery.js
```javascript
const DB = require('../db/operation/models')
// console.log(DB)
const Sample = DB['sample']

Sample.destroy({
  where: {
    id: 1
  }
}).then(record => {
  console.warn(record)
})
```

```
node sniffets/sampleDeleteQuery.js
(node:8485) [SEQUELIZE0002] DeprecationWarning: The logging-option should be either a function or false. Default: console.log
Executing (default): DELETE FROM "samples" WHERE "id" = 1
1
```
sequelize는 영향받은(삭제된) 레코드의 갯수를 출력합니다.

### Instance를 통한 Delete 예제
sniffets/sampleInstanceDeleteQuery.js
```javascript
const DB = require('../db/operation/models')
// console.log(DB)
const Sample = DB['sample']

Sample.findOne({
  where: {
    title: '제목1'
  }
}).then(record => {
  record.title = '제목1 인스턴스를 통해 수정됨'
  return record.destroy()
}).then(record => {
  console.log(record)
})
```

```
$> node sniffets/sampleInstanceDeleteQuery.js 
(node:8709) [SEQUELIZE0002] DeprecationWarning: The logging-option should be either a function or false. Default: console.log
Executing (default): SELECT "id", "title", "description", "createdAt", "updatedAt" FROM "samples" AS "sample" WHERE "sample"."title" = '제목1' LIMIT 1;
Executing (default): DELETE FROM "samples" WHERE "id" = 3
[]
```

### RawQuery 예제
sniffets/sampleRawQuery.js
```javascript
const DB = require('../db/operation/models')
const sequelize = DB.sequelize

// console.log(DB)
sequelize.query(`SELECT "id", "title", "description", "createdAt", "updatedAt" FROM "samples" AS "sample" WHERE "sample"."description" = '내용1' LIMIT 1`).then(result => {
  console.log(result)
})
```

```
$> node sniffets/sampleRawQuery.js 
(node:8822) [SEQUELIZE0002] DeprecationWarning: The logging-option should be either a function or false. Default: console.log
Executing (default): SELECT "id", "title", "description", "createdAt", "updatedAt" FROM "samples" AS "sample" WHERE "sample"."description" = '내용1' LIMIT 1
[ [ { id: 2,
      title: '제목1 인스턴스를 통해 수정됨',
      description: '내용1',
      createdAt: 2019-06-07T05:41:26.020Z,
      updatedAt: 2019-06-07T05:41:33.980Z } ],
  Result {
    command: 'SELECT',
    rowCount: 1,
    oid: null,
    rows: [ [Object] ],
    fields: [ [Field], [Field], [Field], [Field], [Field] ],
    _parsers:
     [ [Function: parser],
       [Function: noParse],
       [Function: noParse],
       [Function: parseDate],
       [Function: parseDate] ],
    _types: TypeOverrides { _types: [Object], text: {}, binary: {} },
    RowCtor: null,
    rowAsArray: false } ]
```

### transaction 사용 예제
#### 수동 트랜잭션 사용 예제(create)
sniffets/sampleCreateTransaction.js
```javascript
const DB = require('../db/operation/models')
// console.log(DB)
const sequelize = DB.sequelize
const Sample = DB['sample']

// 수동 트랜잭션
sequelize.transaction().then(t => {
  return Sample.create({
    title: '제목1',
    description: '내용1'
  }, {
      transaction: t
    }).then(record => {
      if (record.title === '제목1') {
        throw new Error('제목은 제목1일 수 없습니다.')
      }
      return t.commit().then(_ => {
        console.warn(record)
      })
    }).catch(err => {
      // console.error(err)

      return t.rollback().then(_ => {
        console.error(err)
        throw err
      })
    })
})
```

```
$> node sniffets/sampleCreateTransaction.js
(node:9424) [SEQUELIZE0002] DeprecationWarning: The logging-option should be either a function or false. Default: console.log
Executing (e715dc12-c2f6-4d94-b0a6-83920fc97984): START TRANSACTION;
Executing (e715dc12-c2f6-4d94-b0a6-83920fc97984): INSERT INTO "samples" ("id","title","description","createdAt","updatedAt") VALUES (DEFAULT,$1,$2,$3,$4) RETURNING *;
Executing (e715dc12-c2f6-4d94-b0a6-83920fc97984): ROLLBACK;
Error: 제목은 제목1일 수 없습니다.
    at Sample.create.then.record (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/sniffets/sampleCreateTransaction.js:15:15)
    at tryCatcher (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/util.js:16:23)
    at Promise._settlePromiseFromHandler (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/promise.js:512:31)
    at Promise._settlePromise (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/promise.js:569:18)
    at Promise._settlePromise0 (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/promise.js:614:10)
    at Promise._settlePromises (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/promise.js:694:18)
    at _drainQueueStep (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/async.js:138:12)
    at _drainQueue (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/async.js:131:9)
    at Async._drainQueues (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/async.js:147:5)
    at Immediate.Async.drainQueues [as _onImmediate] (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/async.js:17:14)
    at runCallback (timers.js:705:18)
    at tryOnImmediate (timers.js:676:5)
    at processImmediate (timers.js:658:5)
Unhandled rejection Error: 제목은 제목1일 수 없습니다.
    at Sample.create.then.record (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/sniffets/sampleCreateTransaction.js:15:15)
    at tryCatcher (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/util.js:16:23)
    at Promise._settlePromiseFromHandler (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/promise.js:512:31)
    at Promise._settlePromise (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/promise.js:569:18)
    at Promise._settlePromise0 (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/promise.js:614:10)
    at Promise._settlePromises (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/promise.js:694:18)
    at _drainQueueStep (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/async.js:138:12)
    at _drainQueue (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/async.js:131:9)
    at Async._drainQueues (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/async.js:147:5)
    at Immediate.Async.drainQueues [as _onImmediate] (/Users/taeyeongkim/Development/MEASUREAID/mas-backend-microservice/node_modules/bluebird/js/release/async.js:17:14)
    at runCallback (timers.js:705:18)
    at tryOnImmediate (timers.js:676:5)
    at processImmediate (timers.js:658:5)
```

#### 자동 트랜잭션 예제
sniffets/sampleCreateAutoTransaction.js
```javascript
const DB = require('../db/operation/models')
// console.log(DB)
const sequelize = DB.sequelize
const Sample = DB['sample']

// 자동 트랜잭션

sequelize.transaction(t => {
  return Sample.create({
    title: '제목1',
    description: '내용1'
  }, {
      transaction: t
    }).then(record => {
      // if (record.title === '제목1') {
      //   throw new Error('제목은 제목1일 수 없습니다.')
      // }
      console.warn(record)
    }).catch(err => {
      console.error(err)
    })
})

```
**자동 트랜잭션의 경우, commit 과 rollback에 대해 어떤 로직으로 작동되는지 상황에 따라 달라 혼란스러으므로 잘 사용하지 않습니다**

```
node sniffets/sampleCreateAutoTransaction.js
(node:9567) [SEQUELIZE0002] DeprecationWarning: The logging-option should be either a function or false. Default: console.log
Executing (7562ff6c-0ef3-49bd-b72d-a3ab0e203091): START TRANSACTION;
Executing (7562ff6c-0ef3-49bd-b72d-a3ab0e203091): INSERT INTO "samples" ("id","title","description","createdAt","updatedAt") VALUES (DEFAULT,$1,$2,$3,$4) RETURNING *;
sample {
  dataValues:
   { id: 13,
     title: '제목1',
     description: '내용1',
     updatedAt: 2019-06-07T05:58:39.612Z,
     createdAt: 2019-06-07T05:58:39.612Z },
  _previousDataValues:
   { title: '제목1',
     description: '내용1',
     id: 13,
     createdAt: 2019-06-07T05:58:39.612Z,
     updatedAt: 2019-06-07T05:58:39.612Z },
  _changed:
   { title: false,
     description: false,
     id: false,
     createdAt: false,
     updatedAt: false },
  _modelOptions:
   { timestamps: true,
     validate: {},
     freezeTableName: false,
     underscored: false,
     paranoid: false,
     rejectOnEmpty: false,
     whereCollection: null,
     schema: null,
     schemaDelimiter: '',
     defaultScope: {},
     scopes: {},
     indexes: [],
     name: { plural: 'samples', singular: 'sample' },
     omitNull: false,
     comment: '샘플',
     sequelize:
      SequelizeViewsSupport {
        options: [Object],
        config: [Object],
        dialect: [PostgresDialect],
        queryInterface: [QueryInterface],
        models: [Object],
        modelManager: [ModelManager],
        connectionManager: [ConnectionManager],
        importCache: [Object],
        test: [Object] },
     hooks: {} },
  _options:
   { isNewRecord: true,
     _schema: null,
     _schemaDelimiter: '',
     attributes: undefined,
     include: undefined,
     raw: undefined,
     silent: undefined },
  isNewRecord: false }
Executing (7562ff6c-0ef3-49bd-b72d-a3ab0e203091): COMMIT;
```

#### 수동 트랜잭션(수정)
sniffets/sampleUpdateTransaction.js
```javascript
const DB = require('../db/operation/models')
// console.log(DB)
const sequelize = DB.sequelize
const Sample = DB['sample']

// 수동 트랜잭션
sequelize.transaction().then(t => {
  return Sample.update({
    title: '제목1 수정됨'
  }, {
      where: {
        title: '제목1'
      }
    }, {
      transaction: t
    }).then(result => {
      return t.commit().then(_ => {
        console.warn(result)
      })
    }).catch(err => {
      // console.error(err)

      return t.rollback().then(_ => {
        console.error(err)
        throw err
      })
    })
})
```

```
$> node sniffets/sampleUpdateTransaction.js
(node:9724) [SEQUELIZE0002] DeprecationWarning: The logging-option should be either a function or false. Default: console.log
Executing (cbf1b663-9212-402a-a1f5-4f25c7e9f99c): START TRANSACTION;
Executing (default): UPDATE "samples" SET "title"=$1,"updatedAt"=$2 WHERE "title" = $3
Executing (cbf1b663-9212-402a-a1f5-4f25c7e9f99c): COMMIT;
[ 4 ]
```

#### 수동 트랜잭션(삭제)
```javascript
const DB = require('../db/operation/models')
// console.log(DB)
const Sample = DB['sample']
const sequelize = DB.sequelize
sequelize.transaction().then(t => {
  return Sample.destroy({
    where: {
      title: '제목1'
    },
    transaction: t
  }).then(result => {
    return t.commit().then(_ => {
      console.warn(result)
    })
  }).catch(err => {
    // console.error(err)

    return t.rollback().then(_ => {
      console.error(err)
      throw err
    })
  })
})

```

```
node sniffets/sampleDeleteTransaction.js
(node:9920) [SEQUELIZE0002] DeprecationWarning: The logging-option should be either a function or false. Default: console.log
Executing (6a04704a-99e9-4324-9fb6-125807af9dc4): START TRANSACTION;
Executing (6a04704a-99e9-4324-9fb6-125807af9dc4): DELETE FROM "samples" WHERE "title" = '제목1'
Executing (6a04704a-99e9-4324-9fb6-125807af9dc4): COMMIT;
0
```
