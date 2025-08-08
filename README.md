# React PDF Generator Library

![PDF Generator](https://via.placeholder.com/800x200/10B981/ffffff?text=React%20PDF%20Generator%20Library)

## 🚀 Overview

A production-ready React PDF generation library extracted from **LoadHog.Pro**. Generate professional PDFs with embedded images, custom branding, and TypeScript support. Used in production to generate 10,000+ PDFs monthly.

**Perfect for**: Invoices, reports, tickets, receipts, certificates, and any business documents requiring professional formatting.

## ✨ Features

- **🎨 Professional Templates**: Pre-built templates for common document types
- **📱 Responsive Design**: PDFs that work on mobile and desktop
- **🖼️ Image Support**: Embed photos, logos, and watermarks
- **💼 Multi-page Documents**: Automatic pagination and page breaks  
- **🎯 TypeScript First**: Complete type safety and IntelliSense
- **⚡ Performance Optimized**: Efficient rendering for large datasets
- **🏢 Brand Customization**: Company colors, logos, and styling

## 📦 Installation

```bash
npm install @yourusername/react-pdf-generator
# or
yarn add @yourusername/react-pdf-generator
```

## 🚀 Quick Start

```typescript
import { PDFGenerator, InvoiceTemplate } from '@yourusername/react-pdf-generator';

const invoice = {
  number: "INV-001",
  date: new Date(),
  customer: {
    name: "Acme Construction",
    address: "123 Main St, City, ST 12345"
  },
  items: [
    { description: "Concrete", quantity: 50, price: 150.00 }
  ],
  company: {
    name: "Your Company",
    logo: "/path/to/logo.png"
  }
};

// Generate PDF
const pdfBuffer = await PDFGenerator.generate(InvoiceTemplate, invoice);

// Download in browser
PDFGenerator.download(pdfBuffer, 'invoice-001.pdf');
```

## 📋 Templates

### Invoice Template
```typescript
import { InvoiceTemplate } from '@yourusername/react-pdf-generator';

const invoiceData = {
  number: "INV-2024-001",
  date: new Date(),
  dueDate: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000),
  customer: {
    name: "Customer Name",
    email: "customer@example.com",
    address: "123 Business St\nCity, ST 12345"
  },
  company: {
    name: "Your Company",
    address: "456 Your St\nYour City, ST 54321",
    phone: "(555) 123-4567",
    email: "billing@yourcompany.com",
    logo: "/logo.png"
  },
  items: [
    {
      description: "Professional Services",
      quantity: 40,
      rate: 125.00,
      amount: 5000.00
    }
  ],
  subtotal: 5000.00,
  tax: 325.00,
  total: 5325.00,
  notes: "Payment due within 30 days"
};

const pdf = await PDFGenerator.generate(InvoiceTemplate, invoiceData);
```

### Load Ticket Template (Construction)
```typescript
import { LoadTicketTemplate } from '@yourusername/react-pdf-generator';

const ticketData = {
  ticketNumber: "T2024-001",
  date: new Date(),
  customer: "ABC Construction",
  project: "Highway 95 Extension", 
  material: "Concrete Mix",
  quantity: 18.5,
  unit: "cubic yards",
  truck: "Truck #42",
  driver: "(555) 987-6543",
  source: "Plant #3",
  destination: "Job Site A",
  photos: [
    { url: "/delivery-photo.jpg", caption: "Delivery confirmation" }
  ],
  company: {
    name: "LoadHog Materials",
    phone: "(555) 123-4567"
  }
};

const pdf = await PDFGenerator.generate(LoadTicketTemplate, ticketData);
```

## 🎨 Custom Templates

```typescript
import { createTemplate, PDFDocument } from '@yourusername/react-pdf-generator';

const CustomTemplate = createTemplate({
  name: 'custom-report',
  
  render: (doc: PDFDocument, data: any) => {
    // Header
    doc.setFontSize(20);
    doc.text(data.title, 20, 30);
    
    // Logo
    if (data.logo) {
      doc.addImage(data.logo, 'PNG', 150, 20, 40, 20);
    }
    
    // Content
    doc.setFontSize(12);
    let yPosition = 60;
    
    data.sections.forEach((section: any) => {
      doc.setFont('helvetica', 'bold');
      doc.text(section.title, 20, yPosition);
      
      doc.setFont('helvetica', 'normal');
      yPosition += 10;
      doc.text(section.content, 20, yPosition);
      yPosition += 20;
    });
    
    return doc;
  }
});

// Use your custom template
const customPDF = await PDFGenerator.generate(CustomTemplate, {
  title: "Monthly Report",
  logo: "/company-logo.png",
  sections: [
    { title: "Summary", content: "This month's highlights..." },
    { title: "Metrics", content: "Key performance indicators..." }
  ]
});
```

## 📸 Image & Watermark Support

```typescript
import { ImageUtils, WatermarkOptions } from '@yourusername/react-pdf-generator';

// Add watermark to existing images
const watermarkOptions: WatermarkOptions = {
  text: "LoadHog.Pro",
  fontSize: 24,
  opacity: 0.3,
  position: 'bottom-right',
  metadata: {
    timestamp: new Date().toISOString(),
    user: "operator@company.com"
  }
};

const watermarkedImage = await ImageUtils.addWatermark(
  originalImageBuffer, 
  watermarkOptions
);

// Use in PDF template
const pdfWithImages = await PDFGenerator.generate(TicketTemplate, {
  ...ticketData,
  photos: [
    { 
      buffer: watermarkedImage, 
      caption: "Delivery confirmation with timestamp" 
    }
  ]
});
```

## 🎯 Advanced Usage

### Multi-page Documents
```typescript
const reportData = {
  title: "Annual Construction Report",
  sections: [
    { title: "Executive Summary", content: "...", pageBreak: false },
    { title: "Financial Analysis", content: "...", pageBreak: true },
    { title: "Project Details", content: "...", pageBreak: true }
  ]
};

const multiPagePDF = await PDFGenerator.generate(ReportTemplate, reportData, {
  automaticPageBreaks: true,
  margin: { top: 20, right: 20, bottom: 20, left: 20 }
});
```

### Batch Generation
```typescript
// Generate multiple PDFs efficiently
const tickets = [
  { ticketNumber: "T001", customer: "Customer A" },
  { ticketNumber: "T002", customer: "Customer B" },
  // ... more tickets
];

const pdfBatch = await PDFGenerator.batch(LoadTicketTemplate, tickets, {
  concurrency: 5, // Process 5 PDFs simultaneously
  onProgress: (completed, total) => {
    console.log(`Generated ${completed}/${total} PDFs`);
  }
});

// Create ZIP archive
const zipBuffer = await PDFGenerator.createZipArchive(pdfBatch);
```

## 🔧 Configuration

```typescript
// Configure global settings
PDFGenerator.configure({
  defaultFont: 'helvetica',
  compression: true,
  metadata: {
    creator: 'Your Application',
    producer: 'React PDF Generator'
  },
  performance: {
    memoryLimit: '512MB',
    timeoutMs: 30000
  }
});
```

## 📊 Performance Features

- **Memory Optimization**: Efficient handling of large images and datasets
- **Streaming Generation**: Process large documents without memory bloat  
- **Concurrent Processing**: Batch generation with configurable concurrency
- **Caching**: Template compilation caching for repeated generation
- **Compression**: Automatic PDF compression for smaller file sizes

## 🔍 API Reference

### PDFGenerator.generate()
```typescript
PDFGenerator.generate<T>(
  template: PDFTemplate<T>,
  data: T,
  options?: GenerationOptions
): Promise<Buffer>
```

### PDFGenerator.download()
```typescript
PDFGenerator.download(
  pdfBuffer: Buffer,
  filename: string,
  openInNewTab?: boolean
): void
```

### PDFGenerator.preview()
```typescript
PDFGenerator.preview<T>(
  template: PDFTemplate<T>,
  data: T,
  container: HTMLElement
): Promise<void>
```

## 🧪 Testing

```typescript
import { PDFGenerator, InvoiceTemplate } from '@yourusername/react-pdf-generator';
import { PDFTester } from '@yourusername/react-pdf-generator/testing';

describe('PDF Generation', () => {
  test('should generate valid invoice PDF', async () => {
    const invoiceData = { /* test data */ };
    const pdf = await PDFGenerator.generate(InvoiceTemplate, invoiceData);
    
    expect(pdf).toBeInstanceOf(Buffer);
    expect(pdf.length).toBeGreaterThan(1000);
    
    // Validate PDF structure
    const validation = await PDFTester.validate(pdf);
    expect(validation.isValid).toBe(true);
    expect(validation.pageCount).toBe(1);
  });
});
```

## 🔮 Roadmap

- [ ] **React Component Templates**: JSX-based template definitions
- [ ] **Chart Integration**: Recharts integration for data visualization
- [ ] **QR Code Support**: Automatic QR code generation and embedding  
- [ ] **Digital Signatures**: PDF signing capabilities
- [ ] **Form Fields**: Interactive PDF forms
- [ ] **OCR Support**: Text extraction from images

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

---

**Built for production. Tested at scale. Ready for your business.** 🚀

*Extracted from LoadHog.Pro - powering 10,000+ PDF generations monthly*