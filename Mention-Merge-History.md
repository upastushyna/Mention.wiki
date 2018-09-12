**July 16, 2018:**

Project created. Initial commit:
https://github.com/upastushyna/Mention/commit/6611b5649786761efe4732157d253bd943601c98
***
Created .gitignore: https://github.com/upastushyna/Mention/commit/b7b8c226f9991239695f3d86d1b2ef6f16c261d8
***
Updated .gitignore: https://github.com/upastushyna/Mention/commit/b287313323d06354a4cd120e699ab75a73ac226b
***
Deleted vcs.xml: https://github.com/upastushyna/Mention/commit/1e74b883e60e400508e63a832fa8bb57d4f78cd4
***
Added file.txt to store project information: https://github.com/upastushyna/Mention/commit/1d1acb58537de0cf8bd2191d0069dd44564d8153
***
Classes created and deleted to get used to the workflow.

**July 17, 2018:**

Created pom.xml with basic plugins and dependecies: https://github.com/upastushyna/Mention/commit/e4c216a291049a2e400d9fc32e4c64e04ee1b00a
***
Added maven-checkstyle-plugin to pom.xml: https://github.com/upastushyna/Mention/commit/163378f677163d42e65bb52dd298c0771eca074d
***
Added coveralls-maven-plugin to pom.xml:
https://github.com/upastushyna/Mention/commit/b1cdd832ea21b7f833b003a7de7b2dc044b77336
***
Updated maven-checkstyle-plugin in pom.xml:
https://github.com/upastushyna/Mention/commit/bbf5f016f991e66ed8bced4210b6817cf38f4668
***
Created checkstyle_config.xml:
https://github.com/upastushyna/Mention/commit/042e9e8d2b73eb26de496b03cf9e146dc77022e5
***
Updated README.md, added Travis CI badge:
https://github.com/upastushyna/Mention/commit/2cc20dd80f80f0d34e04f5ef00dd326a41996fea
***
Created frontend React app skeleton. Added .gitignore to frontend:
https://github.com/upastushyna/Mention/commit/9d8e60a7f21b5f911324a13697e5cfd768075985
***
Added spring-boot-starter-data-jpa to pom.xml:
https://github.com/upastushyna/Mention/commit/7026fd45ddffdb7cc605ea6406e407804bbe5295
***
Removed an extra .gitignore from frontend package:
https://github.com/upastushyna/Mention/commit/afdb5756cc97b4c80e87b77fa02f9a5f8eba3f12
***
Added a number of dependancies to pom.xml:
-spring-boot-starter-parent
-spring-boot-starter-web
-junit
-mockito
-maven-compiler-plugin
-spring-boot-maven-plugin
https://github.com/upastushyna/Mention/commit/8305672f7c4578e599923623774ff1f46c31ca96
***
Added travis.yml to the project:
https://github.com/upastushyna/Mention/commit/273e6d7ff66adad3a9ff4afcd312f92d337abe59
***
Updated frontend. Changed package.json and manifest.json. Added index.html, index.js, App.js and registerServiceWorker.js. Added basic .css for created files:
https://github.com/upastushyna/Mention/commit/31a87d5f96e561b3fce297f2c7216db2c7717f6d
***
Updated travis.yml with "- mvn clean test" script:
https://github.com/upastushyna/Mention/commit/019bfaac739a4992cf6927781a60f06ed7e93ffe
***
Updated maven-checkstyle-plugin in pom.xml:
https://github.com/upastushyna/Mention/commit/3a1d58213d1b426f1ccbf965ab2802dbfa48c048
***
Updated travis.yml:
https://github.com/upastushyna/Mention/commit/1cff38867a0a33ae9ffaba39f8edc1bc0749671c
***
Added - mvn clean test jacoco:report coveralls:report to travis.yml:
https://github.com/upastushyna/Mention/commit/3e68935ead146ace7934717cf7f37b09f246800a
***
Updated Checkstyle with new indentation rules:
https://github.com/upastushyna/Mention/commit/ab45c5f377ecc26e130ec2c11aa09fe213cb3fb2

**July 18, 2018:**

Updated .gitignore with *.iml and "target" folder. Added additional pom.xml to the server side package. Updated parent pom.xml for proper packaging. Added SpringBootConfiguration.java and HelloMention.java:
https://github.com/upastushyna/Mention/commit/dc3df9a1c57340ee5020994cc070cbf1eb4120ef
***
Updated pom.xml and application.properties to use h2 local database:
https://github.com/upastushyna/Mention/commit/345294636acd1df7f65cc9588c89a20384146f7b

**July 20, 2018:**

Added _(underscore) to naming patterns. Created UserDao and UserService interfaces and implementations. Created User entity and UserController. Moved application.properties and updated database connection properties:
https://github.com/upastushyna/Mention/commit/96f08e86638551abfda1903da44a6267518fe5f4
***
Updated ESLint configuration in .eslintrc and package.json:
https://github.com/upastushyna/Mention/commit/af172587e956aa28e3d32e945d4339a3733838ba

**July 21, 2018:**

Added settings.xml for SonarQube configuration:
https://github.com/upastushyna/Mention/commit/453ad86c555bfd96db605f7ec125357fae8a41ec
***
Implemented React-Route. Updated App.js with routes and created basic page structure with the following components:
Body.js, CreatePost.js, Favorites.js, Messages.js, Navigation.js, Profile.js.
Updated index.js and registerServiceWorker.js:
https://github.com/upastushyna/Mention/commit/ba0abf07a4c5a9977d4ddd4f581645099d085d06
***
Created Post entity, PostController, PostDao and PostService interfaces and implementations. Updated User entity with post mapping:
https://github.com/upastushyna/Mention/commit/983b79d96e2261b096b1d85ea901718889881f04
***
Added SASS compiler, changed gitignore, deleted asset-manifest.json, deleted index.html, deleted manifest.json, deleted service-worker.js, deleted main.9b912786.css.map, deleted main.90800099.js, deleted main.90800099.js.map:
https://github.com/upastushyna/Mention/commit/d0ef49a7890874a757312ee059467a8c0d04e210
***
Configured Stylelint, changed .gitignore, deleted favicon.ico:
https://github.com/upastushyna/Mention/commit/0ee2e20af9c2764f476a395d28b113b409b75a50

**July 23, 2018:**

Added Message entity with all joins. Fixed all the naming in project. No more underscores ¯\_(ツ)_/¯. Changed column names to lowercase in Entities. Changed date creation to @TeMPOraL and @CreateTimestamp, other minor changes. Minor changes. Removed unused imports and dependencies:
https://github.com/upastushyna/Mention/commit/37b1a66960ecdd83b6064d55a4a8a55f2242b076
***
Added 404 page react. Changed 404 page react - deleted <Fragment/> from Homepage component:
https://github.com/upastushyna/Mention/commit/4943260380126462c898ed1059d5eec2289392ee
***
Fixed issues with .css fila paths:
https://github.com/upastushyna/Mention/commit/3a503b07c29c7f16b7b8bd77ab8f77a4ab58b498

**July 24, 2018:**

Added logger. Added slf4j-log4j12. Sorted proper dependencies for slf4j-log4j12 in pom.xml. Removed unnecessary dependencies:
https://github.com/upastushyna/Mention/commit/ba720fbde30d9e6e3c2d3fb951c41eec8e455a54
***
Created fields for Comment entity. Added getters and setters for Comment entity. Added OneTomany and ManyToOne database mapping to Comment entity. Fixed imports in Post class. Fixed checkstyle bugs in Post class. Modifed timestamps, added @EnableJpaAuditing, added @column(name = "comment_id"), fixed typing errors:
https://github.com/upastushyna/Mention/commit/9f45846f58722dfa8bac7aa93acdb283179cc73d
***
Added Lombok data handler and removed old getters and setters in Entities. Added MessageDao and MessageService interfaces and implementations. Created MessageController. Updated User, Post, Comment, Message entities to reflect changes to data handling:
https://github.com/upastushyna/Mention/commit/d15de276f92dfcd3eaaa2a89193d1f8fdfdeecd8
***
Implemented CrudRepository. Implemented JpaRepository, replaced field injection to constructor injection in services implementaitons, removed commented code. Updated travis script and removed Jacoco. Deleted *DaoImpl files. Added constructor injection to all controllers:
https://github.com/upastushyna/Mention/commit/2aed4984b9b50b3e4261def28d1c811b85556f59

**July 25, 2018:**

Created Favotire entity. Added favorites to Post and User entities. Did some code cleaning:
https://github.com/upastushyna/Mention/commit/fa6233362b802829569d4390215d47e11a6a7351
***
Created Chat entity. Added chat to Comment, Post, Message and User entities. Updated Favorite entity:
https://github.com/upastushyna/Mention/commit/5be8a98c2fe1daff9c941a3c9c7b113624d4e9f5
***
Added Chat repo, service, controller. Added favorites to other entities:
https://github.com/upastushyna/Mention/commit/d133ed02f3705ff333b881c65c3c9c25f28ed479
***
Created DAO, Service, Controller for Favorite. Moved @transactional from controller layer to service layer:
https://github.com/upastushyna/Mention/commit/8f2c684e0a20db42966796c4e0509e6044925200
***
Created DAO, Service, Controller for Comment:
https://github.com/upastushyna/Mention/commit/c402b683a453860937c72a54793c0f83108aa6f0
***
Added navigation menu with styles:
https://github.com/upastushyna/Mention/commit/e786de249130105823c16fa811a9e1141bc82876

**July 26, 2018:**

Created Profile entity and added it to other entities:
https://github.com/upastushyna/Mention/commit/8bcc031f6de737e71c553ff5b23b355f01d5f9df

**July 28, 2018:**

Added Profile Dao, Service, Controller. Updated User and Profile entities:
https://github.com/upastushyna/Mention/commit/668d4cb604170708e49c25bbf65f5b65dde85caf
***
Reworked chat and message entities. No need for 3rd column anymore:
https://github.com/upastushyna/Mention/commit/1ac9b42a7c9c9bd7e167cb1e379a52136df11c21

**July 30, 2018:**

Create login page. Created registration page. Fixed BEM names and class names:
https://github.com/upastushyna/Mention/commit/bf5f2a4373902f05c55ae95b48d4a8aa90e66401
***
Created Like Entity, DAO, Service, Controller, Repo. Added Like to User and Post entities:
https://github.com/upastushyna/Mention/commit/2d635e2082df199c0ef270f0bebe9bf98b5236c6
***
Updated Login.js and styles, fixed class names:
https://github.com/upastushyna/Mention/commit/4808f280b36d754ee223bc7003d39013a075be07
***
Created Follow entity. Changed database table column naming. Updated after resoling conflicts in this branch. Changed naming of fields: signer -> followedUser. Fixed Line length. Corrected mapping (follower - followedUsers, followedUser - followers), added @EntityListeners(AuditingEntityListener.class), deleted modifyTimestamp:
https://github.com/upastushyna/Mention/commit/7433a0364d10d20897b44db17e430b6823a152ea
***
Created Follow DAO, Service, Controller:
https://github.com/upastushyna/Mention/commit/e537af62ea09545ecbac98697e55de9b6551127a
***
Renamed DAO package and its contents to Repository. Added @repository annotation to classes in Repository package:
https://github.com/upastushyna/Mention/commit/02eccbfbf41a53fe7e660a354dc6a9915dfe9b21
***
Completed transition from DAO to Repository:
https://github.com/upastushyna/Mention/commit/a143f76704a3bedf23c057356b23e2551b54632e

**August 1, 2018:**

Added simple login with DTO, new Service and new controller. Poulated Database with users on startup:
https://github.com/upastushyna/Mention/commit/0559dfc3e8714b1c01fdf4266c1e2e3fc164fcc0
***
Added proxy. Added user registration on front-end:
https://github.com/upastushyna/Mention/commit/5686af4ada429613c5394841bf6b04118f5f7f4a

**August 2, 2018:**

Added post bean. Filled DB from bean. Reformatted code. Deleted package-lock.json:
https://github.com/upastushyna/Mention/commit/7425dfea677ef3ce110e0f886033744c2fa16832
***
Added Navigation to components. Normalized styles for Login and Registration forms:
https://github.com/upastushyna/Mention/commit/2903e5bd2afd99af7b544e0bf576f7ed58879cbc
***
Created Feed component. Created DTO, Service, Controller for Post viewing:
https://github.com/upastushyna/Mention/commit/e4de73b91440eb78269ab874f65c6ba47ae8ccfe

**August 3, 2018:**

Completed Navigation. Added containers to all components. Fixed styles in Login, Navigation, Registration and Content-Placement:
https://github.com/upastushyna/Mention/commit/86d20dab2f90f297916696e095ea2d4118b4fb1a

**August 4, 2018:**

Added Header to Profile component and styles. Created post with comment form:
https://github.com/upastushyna/Mention/commit/73ca1f1c398f13b74d70b9b1cbb36a08026acd4c

**August 6, 2018:**

Updated Post form:
https://github.com/upastushyna/Mention/commit/3ffaa5f8d42af100879b71a88c543b093aa65083
***
Added JUnit and Hamcrest for testing. Created Test classes skeletons. Added Coveralls to travis.yml. Added front-back posts implementation. Bug fixing:
https://github.com/upastushyna/Mention/commit/0d95c1d888108f27599034323b69e5f66d8a7083
***
Refactored UserBefore class. Fixed UserRepositoryTest:
https://github.com/upastushyna/Mention/commit/08c491cd16922c4490c1cebea75b258ec7f25eee
***
Added styles to comments and posts:
https://github.com/upastushyna/Mention/commit/eebae945db52b2acfb4df79794dc86d08037d56b

**August 7, 2018:**

Added User Page component and actions. Refactoring in "dto" package:
https://github.com/upastushyna/Mention/commit/39660e37327fb880fbfa66fafe7e4582c20c1a0d
***
Implemented Chats. Added list of chats to User. Linked messages with chats:
https://github.com/upastushyna/Mention/commit/dd485b7f7a2726dda642d074eab6b40d3abe5cfc
***
Added the ability to start a chat to User:
https://github.com/upastushyna/Mention/commit/f7280cf79eeb9c2715b5d730bfc7160c98bac665
***
Remade Like. Implemented PostLike and CommentLike:
https://github.com/upastushyna/Mention/commit/0d7aa901645f9a14573e6fdefdf2b581710dc6e4

**August 8, 2018:**

Moved plugins from parent pom.xml to child pom.xml (mention-server back) for coveralls test coverage. Deleted MessageRepositoryTest.java:
https://github.com/upastushyna/Mention/commit/f2615209d9b5b8b8a0e332a8df9f25eb3935936c
***
Added CRUD tests to PostRepository. Updated plugins in parent pom.xml:
https://github.com/upastushyna/Mention/commit/8eb644d447bf051c71d0a293c99feba259aa374d
***
Created MesageContainer and styles for it. Minor changes in other styles:
https://github.com/upastushyna/Mention/commit/c46740cdf034c090e9401b9364ecd013cd6ff798
***
Updated chat component. Testing message creation in chats:
https://github.com/upastushyna/Mention/commit/6b90eeeebbf3fdaf1f7ce968a5a68fd8086299fc
***
Added pom.xml in frontend. Corrected parent pom.xml and mention-server pom.xml server. Created launch scripts:
https://github.com/upastushyna/Mention/commit/153132ee306f190e0cc7779d590bf1744ff013ef

**August 9, 2018:**

Fully implemented chats and messages reading functionality:
https://github.com/upastushyna/Mention/commit/6557797202cd1ed043887737e74f5e38a077e501

**August 10, 2018:**

Added the ability to create posts from the User Profile pages and from Feed:
https://github.com/upastushyna/Mention/commit/72866c6eba9b881959bea556e155e204e018ebec
***
