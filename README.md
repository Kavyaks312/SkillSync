# Employee Training App

A comprehensive training application designed to deliver training materials to employees via WhatsApp. The system supports automated scheduling, multiple employee categories, and various content types.

## Features

- **Employee Management**: Add and categorize employees (Fresher, Experienced, Manager)
- **Training Modules**: Create unlimited training modules with different materials
- **Content Types**: Support for videos, voice messages, text, PDFs, and images
- **WhatsApp Integration**: Automated delivery via WhatsApp messages
- **Scheduling System**: Set start dates, times, and intervals for content delivery
- **Web Interface**: User-friendly dashboard for managing all aspects

## Employee Categories

1. **Fresher**: New employees receiving foundational training
2. **Experienced**: Employees receiving advanced skill training
3. **Manager**: Management personnel receiving leadership training

## Supported Content Types

- **Videos**: MP4, AVI, MOV files (max 16MB)
- **Voice Messages**: MP3, WAV, M4A files (max 16MB)
- **Text Messages**: Direct text content (4096 character limit)
- **PDF Files**: Document sharing (max 16MB)
- **Images**: JPG, PNG, GIF files (max 16MB)

## Installation

### Prerequisites

- Python 3.8 or higher
- Twilio account with WhatsApp enabled
- Valid phone numbers for employees

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd employee-training-app
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On Unix/MacOS
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

5. **Initialize database**
   ```bash
   python app.py
   # This will create the database automatically
   ```

## Configuration

### Environment Variables

Create a `.env` file with the following variables:

```env
SECRET_KEY=your-secret-key-here
DATABASE_URL=sqlite:///training_app.db

# Twilio Configuration
TWILIO_ACCOUNT_SID=your-twilio-account-sid
TWILIO_AUTH_TOKEN=your-twilio-auth-token
TWILIO_WHATSAPP_NUMBER=your-twilio-whatsapp-number
```

### Twilio Setup

1. Sign up for a Twilio account
2. Enable WhatsApp Business API
3. Get your Account SID and Auth Token
4. Configure a WhatsApp-enabled phone number
5. Add these credentials to your `.env` file

## Usage

### 1. Add Employees

1. Navigate to the Employees section
2. Click "Add Employee"
3. Enter employee details including phone number with country code
4. Select appropriate category (Fresher/Experienced/Manager)

### 2. Create Training Modules

1. Go to Training Modules section
2. Click "Add Module"
3. Enter module details and target category
4. Set module order for delivery sequence

### 3. Add Training Materials

1. Select a module from the modules list
2. Click "Add Material"
3. Choose material type (video, voice, text, PDF, image)
4. Upload file or enter text content
5. Set material order within the module

### 4. Schedule Training

1. Navigate to Schedule section
2. Select employees to receive training
3. Choose training module
4. Set start date and time
5. Configure interval between materials
6. Create schedule

## System Architecture

### Database Schema

- **Employees**: Stores employee information and categories
- **Training Modules**: Contains module details and target categories
- **Training Materials**: Individual content items within modules
- **Training Schedules**: Delivery schedules for employees

### WhatsApp Integration

The system uses Twilio's WhatsApp API to send:
- Text messages directly
- Media files via public URLs
- Document attachments

### Scheduling System

- Background scheduler checks for pending messages every 5 minutes
- Messages are sent based on scheduled times
- Failed messages are logged for retry

## File Structure

```
employee-training-app/
├── app.py                 # Main Flask application
├── requirements.txt        # Python dependencies
├── .env.example          # Environment variables template
├── README.md             # This file
├── templates/           # HTML templates
│   ├── base.html
│   ├── dashboard.html
│   ├── employees.html
│   ├── add_employee.html
│   ├── modules.html
│   ├── add_module.html
│   ├── module_materials.html
│   ├── add_material.html
│   └── schedule.html
├── static/              # Static assets
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── main.js
└── uploads/             # Uploaded training materials
```

## API Endpoints

### Employee Management
- `GET /employees` - List all employees
- `POST /employees/add` - Add new employee
- `POST /employees/<id>/toggle` - Activate/deactivate employee

### Training Modules
- `GET /modules` - List all training modules
- `POST /modules/add` - Create new training module
- `GET /modules/<id>/materials` - View module materials
- `POST /modules/<id>/materials/add` - Add material to module

### Scheduling
- `GET /schedule` - Schedule creation interface
- `POST /schedule/create` - Create new training schedule

## Security Considerations

- Phone numbers are validated for format
- File uploads are restricted to allowed types and sizes
- Database connections use parameterized queries
- Environment variables store sensitive credentials

## Troubleshooting

### Common Issues

1. **WhatsApp Messages Not Sending**
   - Verify Twilio credentials
   - Check phone number format (include country code)
   - Ensure recipient has WhatsApp

2. **File Upload Issues**
   - Check file size limits (16MB max)
   - Verify file format is supported
   - Ensure uploads directory has write permissions

3. **Database Issues**
   - Check DATABASE_URL configuration
   - Ensure proper file permissions for SQLite file
   - Run database migration if needed

### Logs

Check the application logs for detailed error information:
- Flask development server logs
- Twilio API response logs
- Database query logs

## Development

### Running in Development Mode

```bash
python app.py
```

The application will be available at `http://localhost:5000`

### Database Migrations

For production deployments with database changes:
```bash
flask db init
flask db migrate -m "Initial migration"
flask db upgrade
```

## Production Deployment

### Considerations

1. Use a production database (PostgreSQL/MySQL)
2. Configure proper web server (Gunicorn/Nginx)
3. Set up SSL certificates
4. Configure proper logging
5. Set up monitoring and alerts

### Environment Setup

```bash
export FLASK_ENV=production
export DATABASE_URL=postgresql://user:pass@localhost/training_db
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions:
- Create an issue in the repository
- Check the troubleshooting section
- Review the documentation

## Roadmap

Future enhancements planned:
- Multi-language support
- Advanced analytics and reporting
- Integration with other messaging platforms
- Mobile app for employees
- AI-powered content recommendations
