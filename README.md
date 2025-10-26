# Face Attendance System

A comprehensive face recognition-based attendance tracking system with mobile app, web admin portal, and AI-powered backend services.

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Mobile App    │    │   Web Admin     │    │   Backend API   │
│   (Flutter)     │    │   (React/Vite)  │    │   (Node.js)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐    ┌─────────────────┐
                    │ Embedding Service│    │   Database      │
                    │   (Python)      │    │ (Postgres+pgvector)│
                    └─────────────────┘    └─────────────────┘
```

## 🚀 Quick Start

### Prerequisites
- **Node.js** 18+ 
- **Python** 3.11+
- **Docker Desktop** (for database)
- **Flutter SDK** 3.9.2+ (for mobile app)

### 1. Start Database
```bash
cd infra
docker compose up -d
```

### 2. Start Backend API
```bash
cd backend
npm install
npm run migrate
npm run seed
npm run dev
```

### 3. Start Embedding Service
```bash
cd embedding-service
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python -m uvicorn src.main:app --host 0.0.0.0 --port 5001
```

### 4. Start Web Admin
```bash
cd web-admin
npm install
npm run dev
```

### 5. Start Mobile App
```bash
cd mobile_app
flutter pub get
flutter run
```

## 📱 Components

### Mobile App (Flutter)
- **Real-time Face Recognition**: Camera-based attendance marking
- **GPS Location Verification**: Ensures attendance from authorized locations
- **Offline Support**: Local data storage with sync capabilities
- **Modern UI**: Clean, intuitive interface with smooth animations

**Location**: `mobile_app/` | **Documentation**: [Mobile App README](mobile_app/README.md)

### Web Admin Portal (React/Vite)
- **User Management**: Create, update, and manage user profiles
- **Photo Upload**: Upload and manage user face photos
- **Training System**: Trigger face embedding generation
- **Attendance Reports**: View and analyze attendance data
- **Dashboard**: Real-time system overview and statistics

**Location**: `web-admin/` | **Documentation**: [Web Admin README](web-admin/README.md)

### Backend API (Node.js/Express)
- **RESTful API**: Complete backend services for all components
- **Authentication**: JWT-based admin and user authentication
- **Database Management**: PostgreSQL with pgvector for embeddings
- **File Storage**: Secure photo upload and management
- **Face Recognition**: Integration with embedding service

**Location**: `backend/` | **Documentation**: [Backend README](backend/README.md)

### Embedding Service (Python/FastAPI)
- **AI-Powered**: ArcFace model for face recognition
- **High Performance**: Optimized for real-time processing
- **Vector Operations**: pgvector integration for similarity search
- **RESTful API**: FastAPI-based service architecture

**Location**: `embedding-service/` | **Documentation**: [Embedding Service README](embedding-service/README.md)

## 🗄️ Database Schema

The system uses PostgreSQL with pgvector extension for efficient vector operations:

- **Users**: User profiles and authentication
- **Photos**: Face photo storage and metadata
- **Embeddings**: Vector representations of faces
- **Attendance**: Attendance logs with location and timestamps
- **Admins**: Admin user management

**Schema**: `infra/db/schema.sql`

## 🔧 Infrastructure

### Docker Services
- **PostgreSQL 16** with pgvector extension
- **Database migrations** and seeding
- **Development environment** setup

### CI/CD Pipeline
- **Automated testing** and deployment
- **Code quality** checks
- **Security scanning**

### Monitoring & Observability
- **Health checks** for all services
- **Performance monitoring**
- **Error tracking** and logging

**Location**: `infra/` | **Documentation**: [Infrastructure README](infra/README.md)

## 📚 Documentation

- **[Getting Started Guide](docs/GETTING_STARTED.md)**: Complete setup instructions
- **[API Documentation](docs/api/)**: OpenAPI specs and Postman collections
- **[Architecture Guide](docs/architecture/)**: System design and modeling
- **[Accuracy Plan](docs/accuracy/)**: Face recognition accuracy optimization
- **[Observability Plan](docs/observability/)**: Monitoring and metrics strategy

## 🧪 Testing

### API Testing
- **Postman Collections**: Complete API test suites
- **Load Testing**: Performance and stress testing
- **Health Checks**: Service availability monitoring

### Mobile App Testing
- **Unit Tests**: Widget and service testing
- **Integration Tests**: End-to-end user flows
- **Device Testing**: Cross-platform compatibility

## 🚀 Deployment

### Development
```bash
# Start all services
npm run dev:all

# Individual services
npm run dev:backend
npm run dev:admin
npm run dev:embedding
```

### Production
- **Docker containers** for all services
- **Kubernetes** orchestration
- **Cloud deployment** (AWS/GCP/Azure)
- **Environment configuration**

## 🔐 Security Features

- **JWT Authentication**: Secure token-based auth
- **Role-based Access**: Admin and user permissions
- **Data Encryption**: Secure photo and data storage
- **Location Verification**: GPS-based attendance validation
- **Rate Limiting**: API protection and abuse prevention

## 📊 Key Features

### Face Recognition
- **Real-time Processing**: Instant face detection and recognition
- **High Accuracy**: Advanced ArcFace model implementation
- **Multiple Users**: Support for unlimited user base
- **Photo Management**: Secure upload and storage system

### Attendance Tracking
- **GPS Verification**: Location-based attendance validation
- **Timestamp Logging**: Precise attendance time tracking
- **History Management**: Complete attendance records
- **Reporting**: Analytics and insights dashboard

### Admin Management
- **User Onboarding**: Easy user registration and photo upload
- **Training System**: Automated face embedding generation
- **Attendance Monitoring**: Real-time attendance tracking
- **System Configuration**: Flexible settings and preferences

## 🌐 API Endpoints

### Backend API (Port 4000)
- `GET /health` - Health check
- `POST /admin/login` - Admin authentication
- `POST /users` - User management
- `POST /attendance` - Attendance logging
- `GET /attendance` - Attendance history

### Embedding Service (Port 5001)
- `GET /health` - Service health
- `POST /embed` - Face embedding generation
- `GET /docs` - Interactive API documentation

## 🔧 Configuration

### Environment Variables
```bash
# Backend
PORT=4000
JWT_SECRET=your-secret-key
DATABASE_URL=postgres://user:pass@host:port/db
EMBED_URL=http://localhost:5001/embed

# Embedding Service
MODEL_PATH=models/arcface_r100.onnx
FACE_DETECTOR_PATH=models/haarcascade_frontalface_default.xml
```

### Default Credentials
- **Admin Email**: admin@example.com
- **Admin Password**: Admin@123

## 🐛 Troubleshooting

### Common Issues
1. **Database Connection**: Check PostgreSQL and pgvector installation
2. **Model Files**: Ensure ArcFace ONNX model is present
3. **Dependencies**: Verify Node.js and Python versions
4. **Port Conflicts**: Check for port 4000, 5001, 5432 availability

### Debug Mode
```bash
# Backend with debug logging
cd backend && npm run dev

# Embedding service with debug
cd embedding-service && python -m uvicorn src.main:app --log-level debug
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: Check the `docs/` folder for detailed guides
- **Issues**: Create an issue in the repository
- **API Testing**: Use the provided Postman collections
- **Database**: Check `infra/db/schema.sql` for schema details

## 🗺️ Roadmap

- [ ] **Mobile App**: Complete Flutter implementation
- [ ] **Production Deployment**: Cloud infrastructure setup
- [ ] **Monitoring**: Advanced observability and metrics
- [ ] **Scaling**: High-throughput optimization
- [ ] **Security**: Enhanced security features
- [ ] **Analytics**: Advanced reporting and insights

---

## 📞 Contact

For questions and support:
- **Repository Issues**: Create an issue in this repository
- **Documentation**: Check the comprehensive docs in the `docs/` folder
- **API Reference**: Use the interactive API documentation

**Built with ❤️ for modern attendance management**