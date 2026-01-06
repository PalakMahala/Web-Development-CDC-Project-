# E-commerce Admin Dashboard

A server-side rendered (SSR) administrative dashboard for managing products in an e-commerce system built with Next.js 14, featuring fast page load times, improved SEO performance, and an efficient interface for administrators.

## 🚀 Features

- **Server-Side Rendering (SSR)** with Next.js 14 for optimal performance and SEO
- **Complete Product Management** - Full CRUD operations for products
- **Multi-step Product Forms** with robust validation using Zod
- **Interactive Data Visualization** - Sales and stock metrics with Recharts
- **Secure Authentication** - Admin-only access with NextAuth.js
- **Image Upload Support** - Ready for Cloudinary/AWS S3 integration
- **Responsive Design** - Built with Tailwind CSS
- **MongoDB Integration** - Mongoose ODM for data management

## 🛠️ Tech Stack

- **Frontend & Backend**: Next.js 14 (App Router)
- **Authentication**: NextAuth.js
- **Database**: MongoDB with Mongoose
- **Validation**: Zod
- **Styling**: Tailwind CSS
- **Charts**: Recharts
- **Form Handling**: React Hook Form
- **TypeScript**: Full type safety

## 📋 Prerequisites

- Node.js 18+ 
- MongoDB (local or cloud)
- npm or yarn

## 🚀 Quick Start

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ecommerce-admin-dashboard
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.local.example .env.local
   ```
   
   Update `.env.local` with your configuration:
   ```env
   MONGODB_URI=mongodb://localhost:27017/ecommerce-admin
   NEXTAUTH_SECRET=your-secret-key-here
   NEXTAUTH_URL=http://localhost:3000
   CLOUDINARY_CLOUD_NAME=your-cloud-name
   CLOUDINARY_API_KEY=your-api-key
   CLOUDINARY_API_SECRET=your-api-secret
   ```

4. **Start MongoDB**
   ```bash
   # If using local MongoDB
   mongod
   ```

5. **Seed the database**
   ```bash
   node scripts/seed.js
   ```

6. **Run the development server**
   ```bash
   npm run dev
   ```

7. **Access the application**
   Open [http://localhost:3000](http://localhost:3000) in your browser

## 🔐 Demo Credentials

Use these credentials to access the admin dashboard:

- **Email**: admin@demo.com
- **Password**: admin123

## 📁 Project Structure

```
├── app/                    # Next.js 14 App Router
│   ├── api/               # API routes
│   ├── auth/              # Authentication pages
│   ├── dashboard/         # Admin dashboard pages
│   └── globals.css        # Global styles
├── components/            # React components
│   ├── auth/             # Authentication components
│   ├── dashboard/        # Dashboard components
│   └── layout/           # Layout components
├── lib/                  # Utility libraries
│   ├── validations/      # Zod schemas
│   ├── auth.ts          # NextAuth configuration
│   └── mongodb.ts       # Database connection
├── models/               # Mongoose models
├── scripts/              # Database seeding scripts
└── types/               # TypeScript type definitions
```

## 🔧 Key Features Explained

### Server-Side Rendering
- All pages are rendered on the server for optimal performance
- SEO-friendly with proper meta tags and structured data
- Fast initial page loads with hydration

### Product Management
- Create, read, update, and delete products
- Advanced search and filtering
- Stock management with low-stock alerts
- Category-based organization

### Authentication & Authorization
- Secure admin-only access
- JWT-based session management
- Role-based permissions

### Data Visualization
- Interactive sales charts
- Stock distribution analytics
- Real-time dashboard metrics

### Form Validation
- Multi-step product creation forms
- Client and server-side validation with Zod
- Real-time error feedback

## 🚀 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy automatically

### Other Platforms
The application can be deployed on any platform that supports Node.js:
- Railway
- Render
- DigitalOcean App Platform
- AWS Amplify

## 🔮 Future Enhancements

- [ ] Image upload with Cloudinary/AWS S3
- [ ] Advanced analytics and reporting
- [ ] Bulk product operations
- [ ] Export/Import functionality
- [ ] Real-time notifications
- [ ] Multi-language support
- [ ] Advanced user management

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter any issues or have questions:

1. Check the [Issues](../../issues) page
2. Create a new issue with detailed information
3. Provide steps to reproduce any bugs

## 🙏 Acknowledgments

- Next.js team for the amazing framework
- Tailwind CSS for the utility-first CSS framework
- Recharts for beautiful data visualization
- MongoDB team for the robust database solution