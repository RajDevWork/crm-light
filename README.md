## Enterprise CRM + Email Campaign Management Platform - MERN Stack
### ARCHITECTURE OVERVIEW
```text
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐            │
│  │   React App  │  │   Mobile     │  │    API Docs  │            │
│  │   (Vite)     │  │   Responsive │  │   (Swagger)  │            │
│  └──────────────┘  └──────────────┘  └──────────────┘            │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                              │
│  ┌──────────────────────────────────────────────────────┐         │
│  │           Nginx (Load Balancer / Reverse Proxy)      │         │
│  └──────────────────────────────────────────────────────┘         │
│                                    │                                │
│  ┌──────────────────────────────────────────────────────┐         │
│  │              Node.js + Express Cluster               │         │
│  │  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐   │         │
│  │  │Worker 1│  │Worker 2│  │Worker 3│  │Worker 4│   │         │
│  │  └────────┘  └────────┘  └────────┘  └────────┘   │         │
│  └──────────────────────────────────────────────────────┘         │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       SERVICE LAYER                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐         │
│  │ Auth Svc │  │User Svc  │  │Campaign  │  │Email Svc │         │
│  │          │  │          │  │   Svc    │  │          │         │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐         │
│  │Lead Svc  │  │Analytics │  │Queue Svc │  │Template  │         │
│  │          │  │   Svc    │  │          │  │   Svc    │         │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘         │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     DATA & CACHE LAYER                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐            │
│  │   MongoDB    │  │    Redis     │  │     S3       │            │
│  │  (Primary)   │  │   (Cache/    │  │   (Files)    │            │
│  │              │  │    Queue)    │  │              │            │
│  └──────────────┘  └──────────────┘  └──────────────┘            │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    EXTERNAL SERVICES                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐         │
│  │ AWS SES  │  │ Mailgun  │  │ SendGrid │  │  SMTP    │         │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘         │
└─────────────────────────────────────────────────────────────────────┘
```
### COMPLETE FOLDER STRUCTURE

```text
crm-lite/
├── frontend/
│   ├── public/
│   │   ├── index.html
│   │   └── favicon.ico
│   ├── src/
│   │   ├── app/
│   │   │   ├── store.js
│   │   │   ├── rootReducer.js
│   │   │   └── hooks.js
│   │   ├── assets/
│   │   │   ├── images/
│   │   │   ├── fonts/
│   │   │   └── styles/
│   │   │       ├── global.css
│   │   │       └── variables.css
│   │   ├── components/
│   │   │   ├── common/
│   │   │   │   ├── Button/
│   │   │   │   │   ├── Button.jsx
│   │   │   │   │   ├── Button.module.css
│   │   │   │   │   └── index.js
│   │   │   │   ├── Input/
│   │   │   │   ├── Modal/
│   │   │   │   ├── Table/
│   │   │   │   ├── Toast/
│   │   │   │   ├── Loader/
│   │   │   │   ├── Pagination/
│   │   │   │   ├── SearchBar/
│   │   │   │   ├── DatePicker/
│   │   │   │   ├── Select/
│   │   │   │   ├── FileUploader/
│   │   │   │   ├── ConfirmDialog/
│   │   │   │   └── EmptyState/
│   │   │   ├── layout/
│   │   │   │   ├── Sidebar/
│   │   │   │   ├── Header/
│   │   │   │   ├── Footer/
│   │   │   │   ├── MainLayout/
│   │   │   │   └── AuthLayout/
│   │   │   └── shared/
│   │   │       ├── Charts/
│   │   │       ├── Forms/
│   │   │       ├── Cards/
│   │   │       └── Widgets/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   │   ├── components/
│   │   │   │   ├── pages/
│   │   │   │   ├── services/
│   │   │   │   ├── hooks/
│   │   │   │   └── authSlice.js
│   │   │   ├── dashboard/
│   │   │   │   ├── components/
│   │   │   │   ├── pages/
│   │   │   │   ├── services/
│   │   │   │   └── dashboardSlice.js
│   │   │   ├── users/
│   │   │   │   ├── components/
│   │   │   │   ├── pages/
│   │   │   │   ├── services/
│   │   │   │   └── usersSlice.js
│   │   │   ├── roles/
│   │   │   │   ├── components/
│   │   │   │   ├── pages/
│   │   │   │   ├── services/
│   │   │   │   └── rolesSlice.js
│   │   │   ├── leads/
│   │   │   │   ├── components/
│   │   │   │   ├── pages/
│   │   │   │   ├── services/
│   │   │   │   └── leadsSlice.js
│   │   │   ├── campaigns/
│   │   │   │   ├── components/
│   │   │   │   ├── pages/
│   │   │   │   ├── services/
│   │   │   │   └── campaignsSlice.js
│   │   │   ├── templates/
│   │   │   │   ├── components/
│   │   │   │   ├── pages/
│   │   │   │   ├── services/
│   │   │   │   └── templatesSlice.js
│   │   │   ├── smtp/
│   │   │   │   ├── components/
│   │   │   │   ├── pages/
│   │   │   │   ├── services/
│   │   │   │   └── smtpSlice.js
│   │   │   ├── analytics/
│   │   │   │   ├── components/
│   │   │   │   ├── pages/
│   │   │   │   ├── services/
│   │   │   │   └── analyticsSlice.js
│   │   │   ├── notifications/
│   │   │   │   ├── components/
│   │   │   │   ├── services/
│   │   │   │   └── notificationsSlice.js
│   │   │   └── settings/
│   │   │       ├── components/
│   │   │       ├── pages/
│   │   │       ├── services/
│   │   │       └── settingsSlice.js
│   │   ├── hooks/
│   │   │   ├── useAuth.js
│   │   │   ├── useRBAC.js
│   │   │   ├── useSocket.js
│   │   │   ├── useDebounce.js
│   │   │   ├── useLocalStorage.js
│   │   │   └── useForm.js
│   │   ├── services/
│   │   │   ├── api.js
│   │   │   ├── authService.js
│   │   │   ├── userService.js
│   │   │   ├── leadService.js
│   │   │   ├── campaignService.js
│   │   │   ├── templateService.js
│   │   │   ├── analyticsService.js
│   │   │   ├── socketService.js
│   │   │   └── uploadService.js
│   │   ├── utils/
│   │   │   ├── constants.js
│   │   │   ├── helpers.js
│   │   │   ├── validators.js
│   │   │   ├── formatters.js
│   │   │   └── errorHandler.js
│   │   ├── routes/
│   │   │   ├── AppRoutes.jsx
│   │   │   ├── PrivateRoute.jsx
│   │   │   ├── PublicRoute.jsx
│   │   │   └── RBACRoute.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── .env
│   ├── .env.example
│   ├── vite.config.js
│   ├── package.json
│   └── Dockerfile
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── database.js
│   │   │   ├── redis.js
│   │   │   ├── socket.js
│   │   │   ├── passport.js
│   │   │   ├── logger.js
│   │   │   ├── swagger.js
│   │   │   ├── rateLimit.js
│   │   │   └── constants.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Role.js
│   │   │   ├── Permission.js
│   │   │   ├── AccessArea.js
│   │   │   ├── SmtpConfig.js
│   │   │   ├── Lead.js
│   │   │   ├── LeadActivity.js
│   │   │   ├── Campaign.js
│   │   │   ├── CampaignStats.js
│   │   │   ├── Template.js
│   │   │   ├── Notification.js
│   │   │   ├── ActivityLog.js
│   │   │   ├── ReconnectFlow.js
│   │   │   ├── FileUpload.js
│   │   │   ├── Team.js
│   │   │   ├── Session.js
│   │   │   ├── EmailValidation.js
│   │   │   └── RefreshToken.js
│   │   ├── repositories/
│   │   │   ├── BaseRepository.js
│   │   │   ├── UserRepository.js
│   │   │   ├── LeadRepository.js
│   │   │   ├── CampaignRepository.js
│   │   │   ├── TemplateRepository.js
│   │   │   └── SmtpRepository.js
│   │   ├── services/
│   │   │   ├── authService.js
│   │   │   ├── userService.js
│   │   │   ├── roleService.js
│   │   │   ├── permissionService.js
│   │   │   ├── leadService.js
│   │   │   ├── campaignService.js
│   │   │   ├── emailService.js
│   │   │   ├── templateService.js
│   │   │   ├── smtpService.js
│   │   │   ├── analyticsService.js
│   │   │   ├── validationService.js
│   │   │   ├── notificationService.js
│   │   │   ├── activityLogService.js
│   │   │   ├── reconnectService.js
│   │   │   ├── fileUploadService.js
│   │   │   ├── queueService.js
│   │   │   ├── cacheService.js
│   │   │   ├── reportService.js
│   │   │   └── exportService.js
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── userController.js
│   │   │   ├── roleController.js
│   │   │   ├── leadController.js
│   │   │   ├── campaignController.js
│   │   │   ├── templateController.js
│   │   │   ├── smtpController.js
│   │   │   ├── analyticsController.js
│   │   │   ├── notificationController.js
│   │   │   ├── reportController.js
│   │   │   ├── settingController.js
│   │   │   └── dashboardController.js
│   │   ├── middleware/
│   │   │   ├── authMiddleware.js
│   │   │   ├── rbacMiddleware.js
│   │   │   ├── validationMiddleware.js
│   │   │   ├── errorMiddleware.js
│   │   │   ├── rateLimitMiddleware.js
│   │   │   ├── auditMiddleware.js
│   │   │   ├── uploadMiddleware.js
│   │   │   ├── cacheMiddleware.js
│   │   │   ├── sanitizeMiddleware.js
│   │   │   ├── compressionMiddleware.js
│   │   │   └── loggingMiddleware.js
│   │   ├── queues/
│   │   │   ├── index.js
│   │   │   ├── workers/
│   │   │   │   ├── campaignWorker.js
│   │   │   │   ├── emailWorker.js
│   │   │   │   ├── validationWorker.js
│   │   │   │   ├── importWorker.js
│   │   │   │   ├── reportWorker.js
│   │   │   │   └── cleanupWorker.js
│   │   │   ├── processors/
│   │   │   │   ├── campaignProcessor.js
│   │   │   │   ├── emailProcessor.js
│   │   │   │   ├── validationProcessor.js
│   │   │   │   └── importProcessor.js
│   │   │   └── schedules/
│   │   │       ├── campaignScheduler.js
│   │   │       ├── reportScheduler.js
│   │   │       └── cleanupScheduler.js
│   │   ├── validations/
│   │   │   ├── authValidation.js
│   │   │   ├── userValidation.js
│   │   │   ├── leadValidation.js
│   │   │   ├── campaignValidation.js
│   │   │   ├── templateValidation.js
│   │   │   ├── smtpValidation.js
│   │   │   └── customValidators.js
│   │   ├── utils/
│   │   │   ├── jwtHelper.js
│   │   │   ├── cryptoHelper.js
│   │   │   ├── emailHelper.js
│   │   │   ├── csvHelper.js
│   │   │   ├── dateHelper.js
│   │   │   ├── logger.js
│   │   │   ├── apiResponse.js
│   │   │   ├── apiError.js
│   │   │   ├── catchAsync.js
│   │   │   ├── pick.js
│   │   │   ├── csvParser.js
│   │   │   └── htmlSanitizer.js
│   │   ├── routes/
│   │   │   ├── v1/
│   │   │   │   ├── authRoutes.js
│   │   │   │   ├── userRoutes.js
│   │   │   │   ├── roleRoutes.js
│   │   │   │   ├── leadRoutes.js
│   │   │   │   ├── campaignRoutes.js
│   │   │   │   ├── templateRoutes.js
│   │   │   │   ├── smtpRoutes.js
│   │   │   │   ├── analyticsRoutes.js
│   │   │   │   ├── notificationRoutes.js
│   │   │   │   ├── reportRoutes.js
│   │   │   │   ├── settingRoutes.js
│   │   │   │   └── dashboardRoutes.js
│   │   │   └── index.js
│   │   ├── sockets/
│   │   │   ├── index.js
│   │   │   ├── events/
│   │   │   │   ├── campaignEvents.js
│   │   │   │   ├── notificationEvents.js
│   │   │   │   ├── leadEvents.js
│   │   │   │   └── analyticsEvents.js
│   │   │   └── handlers/
│   │   │       ├── authHandler.js
│   │   │       └── notificationHandler.js
│   │   ├── jobs/
│   │   │   ├── cronJobs.js
│   │   │   ├── dailyReportJob.js
│   │   │   ├── cleanupJob.js
│   │   │   ├── reconnectJob.js
│   │   │   └── analyticsJob.js
│   │   └── app.js
│   ├── tests/
│   │   ├── unit/
│   │   ├── integration/
│   │   ├── fixtures/
│   │   └── setup.js
│   ├── scripts/
│   │   ├── seedData.js
│   │   ├── migrate.js
│   │   └── backup.js
│   ├── .env
│   ├── .env.example
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── package.json
│   ├── server.js
│   └── ecosystem.config.js
│
├── docker/
│   ├── docker-compose.yml
│   ├── docker-compose.prod.yml
│   ├── nginx/
│   │   ├── nginx.conf
│   │   ├── default.conf
│   │   └── ssl/
│   ├── mongo/
│   │   ├── init.js
│   │   └── mongo.conf
│   └── redis/
│       └── redis.conf
│
├── scripts/
│   ├── deploy.sh
│   ├── backup.sh
│   ├── restore.sh
│   └── healthcheck.sh
│
├── docs/
│   ├── API.md
│   ├── DEPLOYMENT.md
│   ├── ARCHITECTURE.md
│   └── DEVELOPMENT.md
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
│
├── .gitignore
├── README.md
└── LICENSE
```