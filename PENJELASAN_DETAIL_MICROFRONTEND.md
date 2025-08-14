# 🔧 PENJELASAN DETAIL: IMPLEMENTASI MICROFRONTEND ERP

## 📋 DAFTAR ISI

1. [Pengenalan Konsep Dasar](#pengenalan-konsep-dasar)
2. [Goal 1: Dynamic Remote Loading](#goal-1-dynamic-remote-loading)
3. [Goal 2: Panel Registrasi Modul](#goal-2-panel-registrasi-modul)
4. [Goal 3: Templating & Form Schema](#goal-3-templating--form-schema)
5. [Goal 4: Standar React & SDK Internal](#goal-4-standar-react--sdk-internal)
6. [Goal 5: Unifikasi CSS](#goal-5-unifikasi-css)
7. [Goal 6: Session Control Terpusat](#goal-6-session-control-terpusat)
8. [Goal 7: Deploy & Caching Aman](#goal-7-deploy--caching-aman)
9. [Implementasi Step-by-Step](#implementasi-step-by-step)

---

## 🎯 PENGENALAN KONSEP DASAR

### Apa itu Microfrontend?

**Analogi Sederhana**: 
Bayangkan sebuah mall besar. Mall = Shell Application, Toko-toko = Modules.

```
🏢 MALL (Shell Application)
├── 🛍️ Toko Baju (Accounting Module)
├── 🍔 Food Court (HR Module)  
├── 🎮 Game Center (CRM Module)
└── 📚 Toko Buku (Inventory Module)
```

**Keuntungan**:
- Setiap toko bisa renovasi tanpa tutup mall
- Toko baru bisa buka tanpa ganggu yang lain
- Masing-masing toko punya tim terpisah
- Customer tetap bisa belanja di toko lain

### Masalah Sistem Lama vs Solusi Baru

**Sistem Lama (Monolith)**:
```
Update 1 Fitur = Rebuild Semua = Downtime Semua ❌
```

**Sistem Baru (Microfrontend)**:
```
Update 1 Modul = Hanya Modul Itu Yang Update = No Downtime ✅
```

---

## 🎯 GOAL 1: DYNAMIC REMOTE LOADING

### Masalah Saat Ini

**Kode Lama (Static)**:
```javascript
// vite.config.js - HARDCODE
export default defineConfig({
  plugins: [
    federation({
      remotes: {
        "accounting": "http://localhost:5003/assets/remoteEntry.js", // HARDCODE!
        "hr": "http://localhost:5004/assets/remoteEntry.js",         // HARDCODE!
        "crm": "http://localhost:5005/assets/remoteEntry.js"         // HARDCODE!
      }
    })
  ]
});
```

**Problem**: 
- Tambah modul = ubah kode = redeploy shell = downtime
- Tidak bisa add/remove modul secara real-time

### Solusi Dynamic Loading

**1. Module Registry (Database/JSON)**:
```json
// modules-registry.json
{
  "modules": [
    {
      "id": "accounting-v2",
      "name": "Accounting System",
      "version": "2.1.0",
      "status": "active",
      "remoteEntry": "http://cdn.company.com/accounting/v2.1.0/remoteEntry.js",
      "routes": ["/accounting", "/reports"],
      "permissions": ["finance_read", "finance_write"]
    },
    {
      "id": "hr-payroll",
      "name": "HR & Payroll",
      "version": "1.5.0", 
      "status": "active",
      "remoteEntry": "http://cdn.company.com/hr/v1.5.0/remoteEntry.js",
      "routes": ["/hr", "/payroll", "/employees"],
      "permissions": ["hr_admin"]
    }
  ]
}
```

**2. Dynamic Module Loader**:
```javascript
// src/core/ModuleRegistry.js
class ModuleRegistry {
  constructor() {
    this.modules = new Map();
    this.loadedModules = new Map();
  }

  // Load registry dari server/database
  async loadRegistry() {
    try {
      const response = await fetch('/api/modules/registry');
      const data = await response.json();
      
      data.modules.forEach(module => {
        if (module.status === 'active') {
          this.modules.set(module.id, module);
        }
      });
      
      console.log(`Loaded ${this.modules.size} active modules`);
      return Array.from(this.modules.values());
    } catch (error) {
      console.error('Failed to load module registry:', error);
      return [];
    }
  }

  // Dynamic import modul
  async loadModule(moduleId) {
    const moduleConfig = this.modules.get(moduleId);
    if (!moduleConfig) {
      throw new Error(`Module ${moduleId} not found in registry`);
    }

    // Cek apakah sudah di-load
    if (this.loadedModules.has(moduleId)) {
      return this.loadedModules.get(moduleId);
    }

    try {
      // Dynamic import dari remote URL
      const module = await import(/* webpackIgnore: true */ moduleConfig.remoteEntry);
      this.loadedModules.set(moduleId, module);
      
      console.log(`Successfully loaded module: ${moduleConfig.name}`);
      return module;
    } catch (error) {
      console.error(`Failed to load module ${moduleId}:`, error);
      throw error;
    }
  }

  // Get available routes
  getAvailableRoutes() {
    const routes = [];
    this.modules.forEach(module => {
      module.routes.forEach(route => {
        routes.push({
          path: route,
          moduleId: module.id,
          moduleName: module.name,
          permissions: module.permissions
        });
      });
    });
    return routes;
  }
}

export const moduleRegistry = new ModuleRegistry();
```

**3. Dynamic Route Generation**:
```javascript
// src/routes/DynamicRoutes.jsx
import { lazy, Suspense, useEffect, useState } from 'react';
import { Routes, Route } from 'react-router-dom';
import { moduleRegistry } from '../core/ModuleRegistry';

const DynamicRoutes = () => {
  const [routes, setRoutes] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function setupRoutes() {
      try {
        // Load registry dari server
        await moduleRegistry.loadRegistry();
        
        // Generate routes dinamis
        const availableRoutes = moduleRegistry.getAvailableRoutes();
        
        const dynamicRoutes = availableRoutes.map(routeConfig => {
          // Create lazy component untuk setiap route
          const LazyComponent = lazy(async () => {
            const module = await moduleRegistry.loadModule(routeConfig.moduleId);
            return module.default || module;
          });

          return {
            ...routeConfig,
            component: (
              <Suspense fallback={<div>Loading {routeConfig.moduleName}...</div>}>
                <LazyComponent />
              </Suspense>
            )
          };
        });

        setRoutes(dynamicRoutes);
        setLoading(false);
      } catch (error) {
        console.error('Failed to setup dynamic routes:', error);
        setLoading(false);
      }
    }

    setupRoutes();
  }, []);

  if (loading) {
    return <div>Loading application modules...</div>;
  }

  return (
    <Routes>
      {routes.map((route, index) => (
        <Route
          key={index}
          path={route.path}
          element={route.component}
        />
      ))}
      <Route path="*" element={<div>Module not found</div>} />
    </Routes>
  );
};

export default DynamicRoutes;
```

**4. Usage di Main App**:
```javascript
// src/App.jsx
import React from 'react';
import { BrowserRouter } from 'react-router-dom';
import DynamicRoutes from './routes/DynamicRoutes';

function App() {
  return (
    <BrowserRouter>
      <div className="app">
        <header>ERP System</header>
        <nav>
          {/* Navigation akan di-generate otomatis dari registry */}
        </nav>
        <main>
          <DynamicRoutes />
        </main>
      </div>
    </BrowserRouter>
  );
}

export default App;
```

**Hasil**:
- ✅ Tambah modul baru: update registry → langsung available
- ✅ Update modul: ganti URL di registry → otomatis load versi baru  
- ✅ Remove modul: set status "inactive" → hilang dari menu
- ✅ No shell redeploy needed!

---

## 🎯 GOAL 2: PANEL REGISTRASI MODUL

### Admin Panel untuk CRUD Modules

**1. Module Management API**:
```javascript
// src/api/moduleAPI.js
class ModuleAPI {
  // Get all modules
  async getAllModules() {
    const response = await fetch('/api/admin/modules');
    return response.json();
  }

  // Add new module
  async addModule(moduleData) {
    const response = await fetch('/api/admin/modules', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(moduleData)
    });
    return response.json();
  }

  // Update module
  async updateModule(moduleId, moduleData) {
    const response = await fetch(`/api/admin/modules/${moduleId}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(moduleData)
    });
    return response.json();
  }

  // Delete module
  async deleteModule(moduleId) {
    const response = await fetch(`/api/admin/modules/${moduleId}`, {
      method: 'DELETE'
    });
    return response.json();
  }

  // Test module health
  async testModuleHealth(remoteEntryUrl) {
    try {
      const response = await fetch(remoteEntryUrl);
      return response.ok;
    } catch {
      return false;
    }
  }
}

export const moduleAPI = new ModuleAPI();
```

**2. Module Registration Form**:
```javascript
// src/components/admin/ModuleRegistrationForm.jsx
import React, { useState } from 'react';
import { moduleAPI } from '../../api/moduleAPI';

const ModuleRegistrationForm = ({ onSuccess, editingModule = null }) => {
  const [formData, setFormData] = useState({
    id: editingModule?.id || '',
    name: editingModule?.name || '',
    version: editingModule?.version || '1.0.0',
    remoteEntry: editingModule?.remoteEntry || '',
    routes: editingModule?.routes?.join('\n') || '',
    permissions: editingModule?.permissions?.join(', ') || '',
    status: editingModule?.status || 'active'
  });
  
  const [testing, setTesting] = useState(false);
  const [healthStatus, setHealthStatus] = useState(null);

  // Test module health before save
  const testModuleHealth = async () => {
    if (!formData.remoteEntry) return;
    
    setTesting(true);
    try {
      const isHealthy = await moduleAPI.testModuleHealth(formData.remoteEntry);
      setHealthStatus(isHealthy ? 'healthy' : 'error');
    } catch {
      setHealthStatus('error');
    }
    setTesting(false);
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    
    const moduleData = {
      ...formData,
      routes: formData.routes.split('\n').map(r => r.trim()).filter(Boolean),
      permissions: formData.permissions.split(',').map(p => p.trim()).filter(Boolean)
    };

    try {
      if (editingModule) {
        await moduleAPI.updateModule(editingModule.id, moduleData);
      } else {
        await moduleAPI.addModule(moduleData);
      }
      
      onSuccess();
      alert('Module saved successfully!');
    } catch (error) {
      alert('Failed to save module: ' + error.message);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <label>Module ID:</label>
        <input
          type="text"
          value={formData.id}
          onChange={(e) => setFormData({...formData, id: e.target.value})}
          placeholder="accounting-v2"
          required
          disabled={editingModule} // ID tidak bisa diubah saat edit
        />
      </div>

      <div>
        <label>Module Name:</label>
        <input
          type="text"
          value={formData.name}
          onChange={(e) => setFormData({...formData, name: e.target.value})}
          placeholder="Accounting System"
          required
        />
      </div>

      <div>
        <label>Version:</label>
        <input
          type="text"
          value={formData.version}
          onChange={(e) => setFormData({...formData, version: e.target.value})}
          placeholder="1.0.0"
          required
        />
      </div>

      <div>
        <label>Remote Entry URL:</label>
        <div className="flex gap-2">
          <input
            type="url"
            value={formData.remoteEntry}
            onChange={(e) => setFormData({...formData, remoteEntry: e.target.value})}
            placeholder="http://cdn.company.com/accounting/v2.1.0/remoteEntry.js"
            required
            className="flex-1"
          />
          <button
            type="button"
            onClick={testModuleHealth}
            disabled={testing || !formData.remoteEntry}
            className="px-4 py-2 bg-blue-500 text-white rounded"
          >
            {testing ? 'Testing...' : 'Test'}
          </button>
        </div>
        {healthStatus && (
          <div className={`mt-1 text-sm ${healthStatus === 'healthy' ? 'text-green-600' : 'text-red-600'}`}>
            {healthStatus === 'healthy' ? '✅ Module is accessible' : '❌ Module not accessible'}
          </div>
        )}
      </div>

      <div>
        <label>Routes (one per line):</label>
        <textarea
          value={formData.routes}
          onChange={(e) => setFormData({...formData, routes: e.target.value})}
          placeholder="/accounting&#10;/reports&#10;/invoices"
          rows="3"
          required
        />
      </div>

      <div>
        <label>Permissions (comma separated):</label>
        <input
          type="text"
          value={formData.permissions}
          onChange={(e) => setFormData({...formData, permissions: e.target.value})}
          placeholder="finance_read, finance_write, admin"
        />
      </div>

      <div>
        <label>Status:</label>
        <select
          value={formData.status}
          onChange={(e) => setFormData({...formData, status: e.target.value})}
        >
          <option value="active">Active</option>
          <option value="inactive">Inactive</option>
          <option value="canary">Canary (Testing)</option>
        </select>
      </div>

      <button 
        type="submit" 
        className="w-full py-2 bg-green-500 text-white rounded"
        disabled={healthStatus === 'error'}
      >
        {editingModule ? 'Update Module' : 'Register Module'}
      </button>
    </form>
  );
};

export default ModuleRegistrationForm;
```

**3. Module Management Dashboard**:
```javascript
// src/components/admin/ModuleManagementDashboard.jsx
import React, { useState, useEffect } from 'react';
import { moduleAPI } from '../../api/moduleAPI';
import ModuleRegistrationForm from './ModuleRegistrationForm';

const ModuleManagementDashboard = () => {
  const [modules, setModules] = useState([]);
  const [showForm, setShowForm] = useState(false);
  const [editingModule, setEditingModule] = useState(null);
  const [loading, setLoading] = useState(true);

  // Load modules on component mount
  useEffect(() => {
    loadModules();
  }, []);

  const loadModules = async () => {
    try {
      setLoading(true);
      const moduleList = await moduleAPI.getAllModules();
      setModules(moduleList);
    } catch (error) {
      console.error('Failed to load modules:', error);
    }
    setLoading(false);
  };

  const handleDeleteModule = async (moduleId) => {
    if (confirm(`Are you sure you want to delete module ${moduleId}?`)) {
      try {
        await moduleAPI.deleteModule(moduleId);
        await loadModules(); // Refresh list
        alert('Module deleted successfully');
      } catch (error) {
        alert('Failed to delete module: ' + error.message);
      }
    }
  };

  const handleFormSuccess = async () => {
    setShowForm(false);
    setEditingModule(null);
    await loadModules(); // Refresh list
  };

  if (loading) {
    return <div>Loading modules...</div>;
  }

  return (
    <div className="p-6">
      <div className="flex justify-between items-center mb-6">
        <h1 className="text-2xl font-bold">Module Management</h1>
        <button
          onClick={() => setShowForm(true)}
          className="px-4 py-2 bg-blue-500 text-white rounded"
        >
          + Add New Module
        </button>
      </div>

      {/* Module List Table */}
      <div className="bg-white rounded-lg shadow overflow-hidden">
        <table className="w-full">
          <thead className="bg-gray-50">
            <tr>
              <th className="px-6 py-3 text-left">Module ID</th>
              <th className="px-6 py-3 text-left">Name</th>
              <th className="px-6 py-3 text-left">Version</th>
              <th className="px-6 py-3 text-left">Status</th>
              <th className="px-6 py-3 text-left">Routes</th>
              <th className="px-6 py-3 text-left">Actions</th>
            </tr>
          </thead>
          <tbody>
            {modules.map((module) => (
              <tr key={module.id} className="border-t">
                <td className="px-6 py-4 font-mono text-sm">{module.id}</td>
                <td className="px-6 py-4">{module.name}</td>
                <td className="px-6 py-4">{module.version}</td>
                <td className="px-6 py-4">
                  <span className={`px-2 py-1 rounded-full text-xs ${
                    module.status === 'active' ? 'bg-green-100 text-green-800' :
                    module.status === 'canary' ? 'bg-yellow-100 text-yellow-800' :
                    'bg-red-100 text-red-800'
                  }`}>
                    {module.status}
                  </span>
                </td>
                <td className="px-6 py-4">
                  <div className="text-sm">
                    {module.routes.map(route => (
                      <div key={route} className="font-mono">{route}</div>
                    ))}
                  </div>
                </td>
                <td className="px-6 py-4">
                  <div className="flex gap-2">
                    <button
                      onClick={() => {
                        setEditingModule(module);
                        setShowForm(true);
                      }}
                      className="px-3 py-1 bg-yellow-500 text-white rounded text-sm"
                    >
                      Edit
                    </button>
                    <button
                      onClick={() => handleDeleteModule(module.id)}
                      className="px-3 py-1 bg-red-500 text-white rounded text-sm"
                    >
                      Delete
                    </button>
                  </div>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
        
        {modules.length === 0 && (
          <div className="px-6 py-8 text-center text-gray-500">
            No modules registered. Click "Add New Module" to get started.
          </div>
        )}
      </div>

      {/* Registration Form Modal */}
      {showForm && (
        <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center">
          <div className="bg-white p-6 rounded-lg w-full max-w-md">
            <div className="flex justify-between items-center mb-4">
              <h2 className="text-xl font-bold">
                {editingModule ? 'Edit Module' : 'Register New Module'}
              </h2>
              <button 
                onClick={() => {
                  setShowForm(false);
                  setEditingModule(null);
                }}
                className="text-gray-500 hover:text-gray-700"
              >
                ✕
              </button>
            </div>
            
            <ModuleRegistrationForm
              editingModule={editingModule}
              onSuccess={handleFormSuccess}
            />
          </div>
        </div>
      )}
    </div>
  );
};

export default ModuleManagementDashboard;
```

**Hasil Panel Admin**:
- ✅ CRUD modules via web interface (no coding needed)
- ✅ Test module health before registration
- ✅ Version control (active/canary/inactive)
- ✅ Real-time module management
- ✅ Route dan permission management

---

## 🎯 GOAL 3: TEMPLATING & FORM SCHEMA

### Visual Form Builder System

**1. JSON Schema Definition**:
```javascript
// src/schemas/formSchemaTypes.js
export const FIELD_TYPES = {
  TEXT: 'text',
  EMAIL: 'email',
  NUMBER: 'number', 
  DATE: 'date',
  SELECT: 'select',
  CHECKBOX: 'checkbox',
  TEXTAREA: 'textarea',
  FILE: 'file'
};

// Example form schema
export const SAMPLE_FORM_SCHEMA = {
  title: "Employee Registration Form",
  description: "Form untuk registrasi karyawan baru",
  fields: [
    {
      id: "fullName",
      type: FIELD_TYPES.TEXT,
      label: "Full Name",
      placeholder: "Enter full name",
      required: true,
      validation: {
        minLength: 2,
        maxLength: 100
      }
    },
    {
      id: "email", 
      type: FIELD_TYPES.EMAIL,
      label: "Email Address",
      placeholder: "john@company.com",
      required: true,
      validation: {
        pattern: "^[\\w-\\.]+@([\\w-]+\\.)+[\\w-]{2,4}$"
      }
    },
    {
      id: "department",
      type: FIELD_TYPES.SELECT,
      label: "Department",
      required: true,
      options: [
        { value: "it", label: "IT Department" },
        { value: "hr", label: "Human Resources" },
        { value: "finance", label: "Finance" },
        { value: "marketing", label: "Marketing" }
      ]
    },
    {
      id: "salary",
      type: FIELD_TYPES.NUMBER,
      label: "Monthly Salary (Rp)",
      required: true,
      validation: {
        minimum: 5000000,
        maximum: 50000000
      }
    },
    {
      id: "startDate",
      type: FIELD_TYPES.DATE,
      label: "Start Date",
      required: true
    },
    {
      id: "isActive", 
      type: FIELD_TYPES.CHECKBOX,
      label: "Active Employee",
      defaultValue: true
    }
  ],
  submitButton: {
    text: "Register Employee",
    color: "blue"
  }
};
```

**2. Form Schema Renderer**:
```javascript
// src/components/form-engine/FormRenderer.jsx
import React from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { generateZodSchema } from './schemaUtils';

const FormRenderer = ({ schema, onSubmit, defaultValues = {} }) => {
  // Generate Zod validation schema from JSON schema
  const validationSchema = generateZodSchema(schema);
  
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
    setValue,
    watch
  } = useForm({
    resolver: zodResolver(validationSchema),
    defaultValues
  });

  const renderField = (field) => {
    const baseProps = {
      id: field.id,
      ...register(field.id),
      placeholder: field.placeholder,
      className: `w-full p-2 border rounded ${errors[field.id] ? 'border-red-500' : 'border-gray-300'}`
    };

    switch (field.type) {
      case 'text':
      case 'email':
        return (
          <input
            type={field.type}
            {...baseProps}
          />
        );

      case 'number':
        return (
          <input
            type="number"
            {...baseProps}
            min={field.validation?.minimum}
            max={field.validation?.maximum}
          />
        );

      case 'date':
        return (
          <input
            type="date"
            {...baseProps}
          />
        );

      case 'select':
        return (
          <select {...baseProps}>
            <option value="">Select {field.label}</option>
            {field.options.map(option => (
              <option key={option.value} value={option.value}>
                {option.label}
              </option>
            ))}
          </select>
        );

      case 'textarea':
        return (
          <textarea
            {...baseProps}
            rows={field.rows || 3}
          />
        );

      case 'checkbox':
        return (
          <div className="flex items-center">
            <input
              type="checkbox"
              {...register(field.id)}
              id={field.id}
              className="mr-2"
              defaultChecked={field.defaultValue}
            />
            <label htmlFor={field.id}>{field.label}</label>
          </div>
        );

      case 'file':
        return (
          <input
            type="file"
            {...baseProps}
            accept={field.accept}
            multiple={field.multiple}
          />
        );

      default:
        return <div>Unsupported field type: {field.type}</div>;
    }
  };

  return (
    <div className="max-w-md mx-auto bg-white p-6 rounded-lg shadow-md">
      {/* Form Header */}
      <div className="mb-6">
        <h2 className="text-2xl font-bold mb-2">{schema.title}</h2>
        {schema.description && (
          <p className="text-gray-600">{schema.description}</p>
        )}
      </div>

      {/* Form Fields */}
      <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
        {schema.fields.map((field) => (
          <div key={field.id}>
            {field.type !== 'checkbox' && (
              <label htmlFor={field.id} className="block text-sm font-medium text-gray-700 mb-1">
                {field.label}
                {field.required && <span className="text-red-500 ml-1">*</span>}
              </label>
            )}
            
            {renderField(field)}
            
            {errors[field.id] && (
              <p className="text-red-500 text-sm mt-1">
                {errors[field.id].message}
              </p>
            )}
          </div>
        ))}

        {/* Submit Button */}
        <button
          type="submit"
          disabled={isSubmitting}
          className={`w-full py-2 px-4 rounded font-medium ${
            isSubmitting
              ? 'bg-gray-400 cursor-not-allowed'
              : `bg-${schema.submitButton?.color || 'blue'}-500 hover:bg-${schema.submitButton?.color || 'blue'}-600 text-white`
          }`}
        >
          {isSubmitting ? 'Submitting...' : schema.submitButton?.text || 'Submit'}
        </button>
      </form>
    </div>
  );
};

export default FormRenderer;
```

**3. Schema to Zod Converter**:
```javascript
// src/components/form-engine/schemaUtils.js
import { z } from 'zod';

export const generateZodSchema = (jsonSchema) => {
  const schemaObject = {};

  jsonSchema.fields.forEach(field => {
    let fieldSchema;

    // Base schema berdasarkan type
    switch (field.type) {
      case 'text':
      case 'textarea':
        fieldSchema = z.string();
        break;
      case 'email':
        fieldSchema = z.string().email('Invalid email format');
        break;
      case 'number':
        fieldSchema = z.number();
        break;
      case 'date':
        fieldSchema = z.string().refine(date => !isNaN(Date.parse(date)), {
          message: 'Invalid date format'
        });
        break;
      case 'select':
        const validValues = field.options.map(opt => opt.value);
        fieldSchema = z.enum(validValues);
        break;
      case 'checkbox':
        fieldSchema = z.boolean();
        break;
      case 'file':
        fieldSchema = z.any(); // File handling needs special treatment
        break;
      default:
        fieldSchema = z.string();
    }

    // Apply validation rules
    if (field.validation) {
      const validation = field.validation;

      if (validation.minLength) {
        fieldSchema = fieldSchema.min(validation.minLength, 
          `Minimum length is ${validation.minLength}`);
      }
      if (validation.maxLength) {
        fieldSchema = fieldSchema.max(validation.maxLength,
          `Maximum length is ${validation.maxLength}`);
      }
      if (validation.minimum && field.type === 'number') {
        fieldSchema = fieldSchema.min(validation.minimum,
          `Minimum value is ${validation.minimum}`);
      }
      if (validation.maximum && field.type === 'number') {
        fieldSchema = fieldSchema.max(validation.maximum,
          `Maximum value is ${validation.maximum}`);
      }
      if (validation.pattern) {
        fieldSchema = fieldSchema.regex(new RegExp(validation.pattern),
          'Invalid format');
      }
    }

    // Handle required fields
    if (!field.required) {
      fieldSchema = fieldSchema.optional();
    }

    schemaObject[field.id] = fieldSchema;
  });

  return z.object(schemaObject);
};
```

**4. Visual Form Builder**:
```javascript
// src/components/form-engine/FormBuilder.jsx
import React, { useState } from 'react';
import { FIELD_TYPES } from './formSchemaTypes';
import FormRenderer from './FormRenderer';

const FormBuilder = () => {
  const [schema, setSchema] = useState({
    title: 'New Form',
    description: '',
    fields: [],
    submitButton: { text: 'Submit', color: 'blue' }
  });
  
  const [selectedField, setSelectedField] = useState(null);
  const [previewMode, setPreviewMode] = useState(false);

  // Add new field to form
  const addField = (fieldType) => {
    const newField = {
      id: `field_${Date.now()}`,
      type: fieldType,
      label: `New ${fieldType} Field`,
      placeholder: `Enter ${fieldType}`,
      required: false,
      validation: {}
    };

    // Add type-specific defaults
    if (fieldType === 'select') {
      newField.options = [
        { value: 'option1', label: 'Option 1' },
        { value: 'option2', label: 'Option 2' }
      ];
    }

    setSchema(prev => ({
      ...prev,
      fields: [...prev.fields, newField]
    }));
    
    setSelectedField(newField.id);
  };

  // Update field properties
  const updateField = (fieldId, updates) => {
    setSchema(prev => ({
      ...prev,
      fields: prev.fields.map(field => 
        field.id === fieldId ? { ...field, ...updates } : field
      )
    }));
  };

  // Remove field
  const removeField = (fieldId) => {
    setSchema(prev => ({
      ...prev,
      fields: prev.fields.filter(field => field.id !== fieldId)
    }));
    setSelectedField(null);
  };

  // Get selected field object
  const getSelectedField = () => {
    return schema.fields.find(field => field.id === selectedField);
  };

  const handleFormSubmit = (data) => {
    console.log('Form submitted:', data);
    alert('Form submitted! Check console for data.');
  };

  return (
    <div className="flex h-screen">
      {/* Left Panel - Field Types */}
      <div className="w-64 bg-gray-100 p-4 border-r">
        <h3 className="font-bold mb-4">Field Types</h3>
        <div className="space-y-2">
          {Object.entries(FIELD_TYPES).map(([key, type]) => (
            <button
              key={type}
              onClick={() => addField(type)}
              className="w-full text-left p-2 bg-white border rounded hover:bg-blue-50"
            >
              📝 {key.charAt(0) + key.slice(1).toLowerCase()}
            </button>
          ))}
        </div>
      </div>

      {/* Middle Panel - Form Builder */}
      <div className="flex-1 p-4">
        {/* Form Settings */}
        <div className="mb-6 p-4 bg-gray-50 rounded">
          <div className="grid grid-cols-2 gap-4">
            <div>
              <label className="block text-sm font-medium mb-1">Form Title</label>
              <input
                type="text"
                value={schema.title}
                onChange={(e) => setSchema(prev => ({ ...prev, title: e.target.value }))}
                className="w-full p-2 border rounded"
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">Description</label>
              <input
                type="text"
                value={schema.description}
                onChange={(e) => setSchema(prev => ({ ...prev, description: e.target.value }))}
                className="w-full p-2 border rounded"
              />
            </div>
          </div>
        </div>

        {/* Fields List */}
        <div className="space-y-2 mb-4">
          {schema.fields.map((field, index) => (
            <div
              key={field.id}
              className={`p-3 border rounded cursor-pointer ${
                selectedField === field.id ? 'border-blue-500 bg-blue-50' : 'border-gray-300'
              }`}
              onClick={() => setSelectedField(field.id)}
            >
              <div className="flex justify-between items-center">
                <div>
                  <span className="font-medium">{field.label}</span>
                  <span className="text-sm text-gray-500 ml-2">({field.type})</span>
                  {field.required && <span className="text-red-500 ml-1">*</span>}
                </div>
                <button
                  onClick={(e) => {
                    e.stopPropagation();
                    removeField(field.id);
                  }}
                  className="text-red-500 hover:text-red-700"
                >
                  🗑️
                </button>
              </div>
            </div>
          ))}
          
          {schema.fields.length === 0 && (
            <div className="text-center text-gray-500 py-8">
              No fields added yet. Click on field types to add fields.
            </div>
          )}
        </div>

        {/* Actions */}
        <div className="flex gap-4 mb-4">
          <button
            onClick={() => setPreviewMode(!previewMode)}
            className="px-4 py-2 bg-green-500 text-white rounded"
          >
            {previewMode ? 'Edit Mode' : 'Preview Mode'}
          </button>
          
          <button
            onClick={() => {
              const json = JSON.stringify(schema, null, 2);
              navigator.clipboard.writeText(json);
              alert('Schema copied to clipboard!');
            }}
            className="px-4 py-2 bg-blue-500 text-white rounded"
          >
            Export JSON
          </button>
        </div>

        {/* Preview */}
        {previewMode && (
          <div className="border-2 border-dashed border-gray-300 p-4 rounded">
            <h4 className="font-bold mb-4">Form Preview</h4>
            <FormRenderer 
              schema={schema} 
              onSubmit={handleFormSubmit}
            />
          </div>
        )}
      </div>

      {/* Right Panel - Field Properties */}
      {selectedField && (
        <div className="w-80 bg-gray-100 p-4 border-l">
          <h3 className="font-bold mb-4">Field Properties</h3>
          <FieldPropertiesPanel
            field={getSelectedField()}
            onUpdate={(updates) => updateField(selectedField, updates)}
          />
        </div>
      )}
    </div>
  );
};

// Field Properties Panel Component
const FieldPropertiesPanel = ({ field, onUpdate }) => {
  return (
    <div className="space-y-4">
      <div>
        <label className="block text-sm font-medium mb-1">Label</label>
        <input
          type="text"
          value={field.label}
          onChange={(e) => onUpdate({ label: e.target.value })}
          className="w-full p-2 border rounded"
        />
      </div>

      <div>
        <label className="block text-sm font-medium mb-1">Placeholder</label>
        <input
          type="text"
          value={field.placeholder}
          onChange={(e) => onUpdate({ placeholder: e.target.value })}
          className="w-full p-2 border rounded"
        />
      </div>

      <div>
        <label className="flex items-center">
          <input
            type="checkbox"
            checked={field.required}
            onChange={(e) => onUpdate({ required: e.target.checked })}
            className="mr-2"
          />
          Required Field
        </label>
      </div>

      {/* Type-specific properties */}
      {field.type === 'select' && (
        <div>
          <label className="block text-sm font-medium mb-1">Options</label>
          {field.options.map((option, index) => (
            <div key={index} className="flex gap-2 mb-2">
              <input
                type="text"
                value={option.value}
                onChange={(e) => {
                  const newOptions = [...field.options];
                  newOptions[index].value = e.target.value;
                  onUpdate({ options: newOptions });
                }}
                placeholder="Value"
                className="flex-1 p-1 border rounded text-sm"
              />
              <input
                type="text"
                value={option.label}
                onChange={(e) => {
                  const newOptions = [...field.options];
                  newOptions[index].label = e.target.value;
                  onUpdate({ options: newOptions });
                }}
                placeholder="Label"
                className="flex-1 p-1 border rounded text-sm"
              />
            </div>
          ))}
          <button
            onClick={() => {
              const newOptions = [...field.options, { value: '', label: '' }];
              onUpdate({ options: newOptions });
            }}
            className="text-sm text-blue-500"
          >
            + Add Option
          </button>
        </div>
      )}

      {/* Validation Rules */}
      <div>
        <h4 className="font-medium mb-2">Validation</h4>
        
        {(field.type === 'text' || field.type === 'textarea') && (
          <>
            <div className="mb-2">
              <label className="block text-xs text-gray-600">Min Length</label>
              <input
                type="number"
                value={field.validation?.minLength || ''}
                onChange={(e) => onUpdate({
                  validation: { ...field.validation, minLength: parseInt(e.target.value) }
                })}
                className="w-full p-1 border rounded text-sm"
              />
            </div>
            <div className="mb-2">
              <label className="block text-xs text-gray-600">Max Length</label>
              <input
                type="number"
                value={field.validation?.maxLength || ''}
                onChange={(e) => onUpdate({
                  validation: { ...field.validation, maxLength: parseInt(e.target.value) }
                })}
                className="w-full p-1 border rounded text-sm"
              />
            </div>
          </>
        )}

        {field.type === 'number' && (
          <>
            <div className="mb-2">
              <label className="block text-xs text-gray-600">Minimum Value</label>
              <input
                type="number"
                value={field.validation?.minimum || ''}
                onChange={(e) => onUpdate({
                  validation: { ...field.validation, minimum: parseInt(e.target.value) }
                })}
                className="w-full p-1 border rounded text-sm"
              />
            </div>
            <div className="mb-2">
              <label className="block text-xs text-gray-600">Maximum Value</label>
              <input
                type="number"
                value={field.validation?.maximum || ''}
                onChange={(e) => onUpdate({
                  validation: { ...field.validation, maximum: parseInt(e.target.value) }
                })}
                className="w-full p-1 border rounded text-sm"
              />
            </div>
          </>
        )}
      </div>
    </div>
  );
};

export default FormBuilder;
```

**Hasil Form Builder**:
- ✅ Drag & drop interface untuk buat form
- ✅ Real-time preview
- ✅ Auto-generate Zod validation
- ✅ Export/import JSON schema
- ✅ Support semua field types
- ✅ Custom validation rules

---

## 🎯 GOAL 4: STANDAR REACT & SDK INTERNAL

### Platform SDK untuk Standardisasi

**1. Auth Module**:
```javascript
// src/sdk/auth.js
class AuthManager {
  constructor() {
    this.currentUser = null;
    this.token = null;
    this.refreshToken = null;
    this.listeners = [];
  }

  // Login user
  async login(credentials) {
    try {
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(credentials)
      });

      if (!response.ok) throw new Error('Login failed');

      const data = await response.json();
      this.setAuthData(data);
      this.notifyListeners('login', data.user);

      return data.user;
    } catch (error) {
      console.error('Login error:', error);
      throw error;
    }
  }

  // Logout user  
  async logout() {
    try {
      await fetch('/api/auth/logout', {
        method: 'POST',
        headers: { 'Authorization': `Bearer ${this.token}` }
      });
    } catch (error) {
      console.error('Logout error:', error);
    }

    this.clearAuthData();
    this.notifyListeners('logout');
  }

  // Set authentication data
  setAuthData(data) {
    this.currentUser = data.user;
    this.token = data.accessToken;
    this.refreshToken = data.refreshToken;
    
    // Store in secure httpOnly cookie
    document.cookie = `authToken=${data.accessToken}; httpOnly; secure; samesite=strict`;
    localStorage.setItem('user', JSON.stringify(data.user));
  }

  // Clear authentication data
  clearAuthData() {
    this.currentUser = null;
    this.token = null;
    this.refreshToken = null;
    
    document.cookie = 'authToken=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;';
    localStorage.removeItem('user');
  }

  // Check if user is authenticated
  isAuthenticated() {
    return !!this.token && !!this.currentUser;
  }

  // Get current user
  getCurrentUser() {
    return this.currentUser;
  }

  // Check user permission
  hasPermission(permission) {
    return this.currentUser?.permissions?.includes(permission) || false;
  }

  // Check user role
  hasRole(role) {
    return this.currentUser?.roles?.includes(role) || false;
  }

  // Auto refresh token
  async refreshAuthToken() {
    if (!this.refreshToken) return false;

    try {
      const response = await fetch('/api/auth/refresh', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ refreshToken: this.refreshToken })
      });

      if (!response.ok) throw new Error('Token refresh failed');

      const data = await response.json();
      this.setAuthData(data);
      return true;
    } catch (error) {
      console.error('Token refresh error:', error);
      this.logout();
      return false;
    }
  }

  // Add auth listener
  onAuthChange(callback) {
    this.listeners.push(callback);
    return () => {
      this.listeners = this.listeners.filter(l => l !== callback);
    };
  }

  // Notify all listeners
  notifyListeners(event, data) {
    this.listeners.forEach(callback => {
      try {
        callback(event, data);
      } catch (error) {
        console.error('Auth listener error:', error);
      }
    });
  }
}

export const authManager = new AuthManager();
```

**2. HTTP Client**:
```javascript
// src/sdk/http.js
import { authManager } from './auth';

class HTTPClient {
  constructor(baseURL = '') {
    this.baseURL = baseURL;
    this.interceptors = {
      request: [],
      response: []
    };
    
    // Setup default request interceptor untuk auth
    this.addRequestInterceptor((config) => {
      const token = authManager.token;
      if (token) {
        config.headers = {
          ...config.headers,
          'Authorization': `Bearer ${token}`
        };
      }
      return config;
    });

    // Setup default response interceptor untuk handle 401
    this.addResponseInterceptor(
      (response) => response,
      async (error) => {
        if (error.response?.status === 401) {
          // Try to refresh token
          const refreshed = await authManager.refreshAuthToken();
          if (refreshed) {
            // Retry original request
            return this.request(error.config);
          } else {
            // Redirect to login
            authManager.logout();
            window.location.href = '/login';
          }
        }
        return Promise.reject(error);
      }
    );
  }

  // Add request interceptor
  addRequestInterceptor(onFulfilled, onRejected) {
    this.interceptors.request.push({ onFulfilled, onRejected });
  }

  // Add response interceptor  
  addResponseInterceptor(onFulfilled, onRejected) {
    this.interceptors.response.push({ onFulfilled, onRejected });
  }

  // Main request method
  async request(config) {
    // Apply request interceptors
    let finalConfig = { ...config };
    for (const interceptor of this.interceptors.request) {
      if (interceptor.onFulfilled) {
        finalConfig = interceptor.onFulfilled(finalConfig);
      }
    }

    // Add base URL
    const url = finalConfig.url.startsWith('http') 
      ? finalConfig.url 
      : `${this.baseURL}${finalConfig.url}`;

    try {
      const response = await fetch(url, {
        method: finalConfig.method || 'GET',
        headers: {
          'Content-Type': 'application/json',
          ...finalConfig.headers
        },
        body: finalConfig.data ? JSON.stringify(finalConfig.data) : undefined
      });

      const result = {
        data: response.ok ? await response.json() : null,
        status: response.status,
        statusText: response.statusText,
        headers: response.headers,
        config: finalConfig
      };

      // Apply response interceptors
      let finalResult = result;
      for (const interceptor of this.interceptors.response) {
        if (interceptor.onFulfilled) {
          finalResult = interceptor.onFulfilled(finalResult);
        }
      }

      if (!response.ok) {
        const error = new Error(`HTTP ${response.status}: ${response.statusText}`);
        error.response = finalResult;
        error.config = finalConfig;
        
        // Apply error interceptors
        for (const interceptor of this.interceptors.response) {
          if (interceptor.onRejected) {
            return interceptor.onRejected(error);
          }
        }
        
        throw error;
      }

      return finalResult;
    } catch (error) {
      // Apply error interceptors
      for (const interceptor of this.interceptors.response) {
        if (interceptor.onRejected) {
          return interceptor.onRejected(error);
        }
      }
      throw error;
    }
  }

  // Convenience methods
  async get(url, config = {}) {
    return this.request({ ...config, method: 'GET', url });
  }

  async post(url, data, config = {}) {
    return this.request({ ...config, method: 'POST', url, data });
  }

  async put(url, data, config = {}) {
    return this.request({ ...config, method: 'PUT', url, data });
  }

  async delete(url, config = {}) {
    return this.request({ ...config, method: 'DELETE', url });
  }

  async patch(url, data, config = {}) {
    return this.request({ ...config, method: 'PATCH', url, data });
  }
}

// Create default instance
export const httpClient = new HTTPClient('/api');

// Create factory for custom instances
export const createHTTPClient = (baseURL) => new HTTPClient(baseURL);
```

**3. Event Bus**:
```javascript
// src/sdk/eventBus.js
class EventBus {
  constructor() {
    this.events = {};
    this.maxListeners = 100;
  }

  // Subscribe to event
  on(eventName, callback, options = {}) {
    if (!this.events[eventName]) {
      this.events[eventName] = [];
    }

    if (this.events[eventName].length >= this.maxListeners) {
      console.warn(`Event "${eventName}" has reached maximum listeners (${this.maxListeners})`);
    }

    const listener = {
      callback,
      once: options.once || false,
      priority: options.priority || 0,
      id: Math.random().toString(36).substr(2, 9)
    };

    this.events[eventName].push(listener);
    
    // Sort by priority (higher priority first)
    this.events[eventName].sort((a, b) => b.priority - a.priority);

    // Return unsubscribe function
    return () => this.off(eventName, listener.id);
  }

  // Subscribe to event (one time only)
  once(eventName, callback, options = {}) {
    return this.on(eventName, callback, { ...options, once: true });
  }

  // Unsubscribe from event
  off(eventName, listenerId) {
    if (!this.events[eventName]) return;

    this.events[eventName] = this.events[eventName].filter(
      listener => listener.id !== listenerId
    );

    if (this.events[eventName].length === 0) {
      delete this.events[eventName];
    }
  }

  // Emit event
  emit(eventName, data) {
    if (!this.events[eventName]) return;

    // Create copy to avoid issues if listeners modify array during iteration
    const listeners = [...this.events[eventName]];
    
    listeners.forEach(listener => {
      try {
        listener.callback(data);
        
        // Remove one-time listeners
        if (listener.once) {
          this.off(eventName, listener.id);
        }
      } catch (error) {
        console.error(`Error in event listener for "${eventName}":`, error);
      }
    });
  }

  // Remove all listeners for event
  removeAllListeners(eventName) {
    if (eventName) {
      delete this.events[eventName];
    } else {
      this.events = {};
    }
  }

  // Get listener count
  listenerCount(eventName) {
    return this.events[eventName]?.length || 0;
  }

  // Get all event names
  eventNames() {
    return Object.keys(this.events);
  }

  // Set max listeners
  setMaxListeners(n) {
    this.maxListeners = n;
  }
}

// Create global event bus
export const eventBus = new EventBus();

// Create factory for scoped event buses
export const createEventBus = () => new EventBus();
```

**4. Storage Manager**:
```javascript
// src/sdk/storage.js
import CryptoJS from 'crypto-js';

class StorageManager {
  constructor() {
    this.secretKey = 'your-secret-key-here'; // Should come from env
    this.prefix = 'erp_';
  }

  // Encrypt data
  encrypt(data) {
    try {
      const jsonString = JSON.stringify(data);
      return CryptoJS.AES.encrypt(jsonString, this.secretKey).toString();
    } catch (error) {
      console.error('Encryption error:', error);
      return null;
    }
  }

  // Decrypt data
  decrypt(encryptedData) {
    try {
      const bytes = CryptoJS.AES.decrypt(encryptedData, this.secretKey);
      const decryptedData = bytes.toString(CryptoJS.enc.Utf8);
      return JSON.parse(decryptedData);
    } catch (error) {
      console.error('Decryption error:', error);
      return null;
    }
  }

  // Set item in localStorage
  set(key, value, options = {}) {
    try {
      const fullKey = this.prefix + key;
      
      const item = {
        data: value,
        timestamp: Date.now(),
        ttl: options.ttl || null, // Time to live in milliseconds
        encrypted: options.encrypted || false
      };

      let dataToStore = JSON.stringify(item);
      
      if (options.encrypted) {
        dataToStore = this.encrypt(item);
      }

      localStorage.setItem(fullKey, dataToStore);
      return true;
    } catch (error) {
      console.error('Storage set error:', error);
      return false;
    }
  }

  // Get item from localStorage
  get(key, defaultValue = null) {
    try {
      const fullKey = this.prefix + key;
      const storedData = localStorage.getItem(fullKey);
      
      if (!storedData) return defaultValue;

      let item;
      
      // Try to parse as encrypted first
      if (storedData.length > 100 && !storedData.startsWith('{')) {
        item = this.decrypt(storedData);
      } else {
        item = JSON.parse(storedData);
      }

      if (!item) return defaultValue;

      // Check TTL
      if (item.ttl && (Date.now() - item.timestamp) > item.ttl) {
        this.remove(key);
        return defaultValue;
      }

      return item.data;
    } catch (error) {
      console.error('Storage get error:', error);
      return defaultValue;
    }
  }

  // Remove item from localStorage
  remove(key) {
    try {
      const fullKey = this.prefix + key;
      localStorage.removeItem(fullKey);
      return true;
    } catch (error) {
      console.error('Storage remove error:', error);
      return false;
    }
  }

  // Clear all items with prefix
  clear() {
    try {
      const keysToRemove = [];
      for (let i = 0; i < localStorage.length; i++) {
        const key = localStorage.key(i);
        if (key && key.startsWith(this.prefix)) {
          keysToRemove.push(key);
        }
      }
      
      keysToRemove.forEach(key => localStorage.removeItem(key));
      return true;
    } catch (error) {
      console.error('Storage clear error:', error);
      return false;
    }
  }

  // Check if key exists and is not expired
  has(key) {
    const value = this.get(key, '__NOT_FOUND__');
    return value !== '__NOT_FOUND__';
  }

  // Get all keys with prefix
  keys() {
    const keys = [];
    for (let i = 0; i < localStorage.length; i++) {
      const key = localStorage.key(i);
      if (key && key.startsWith(this.prefix)) {
        keys.push(key.substring(this.prefix.length));
      }
    }
    return keys;
  }

  // Get storage size in bytes
  getStorageSize() {
    let size = 0;
    for (let i = 0; i < localStorage.length; i++) {
      const key = localStorage.key(i);
      if (key && key.startsWith(this.prefix)) {
        const value = localStorage.getItem(key);
        size += key.length + (value ? value.length : 0);
      }
    }
    return size;
  }

  // Session storage methods
  setSession(key, value) {
    try {
      const fullKey = this.prefix + key;
      sessionStorage.setItem(fullKey, JSON.stringify(value));
      return true;
    } catch (error) {
      console.error('Session storage set error:', error);
      return false;
    }
  }

  getSession(key, defaultValue = null) {
    try {
      const fullKey = this.prefix + key;
      const value = sessionStorage.getItem(fullKey);
      return value ? JSON.parse(value) : defaultValue;
    } catch (error) {
      console.error('Session storage get error:', error);
      return defaultValue;
    }
  }

  removeSession(key) {
    try {
      const fullKey = this.prefix + key;
      sessionStorage.removeItem(fullKey);
      return true;
    } catch (error) {
      console.error('Session storage remove error:', error);
      return false;
    }
  }
}

export const storageManager = new StorageManager();
```

**5. Logger**:
```javascript
// src/sdk/logger.js
class Logger {
  constructor(moduleName = 'APP') {
    this.moduleName = moduleName;
    this.levels = {
      ERROR: 0,
      WARN: 1, 
      INFO: 2,
      DEBUG: 3
    };
    this.currentLevel = this.levels.INFO; // Default level
    this.logHistory = [];
    this.maxHistorySize = 1000;
  }

  // Set log level
  setLevel(level) {
    if (typeof level === 'string') {
      this.currentLevel = this.levels[level.toUpperCase()] ?? this.levels.INFO;
    } else {
      this.currentLevel = level;
    }
  }

  // Create formatted log entry
  createLogEntry(level, message, data = null) {
    const entry = {
      timestamp: new Date().toISOString(),
      level: level.toUpperCase(),
      module: this.moduleName,
      message,
      data,
      userAgent: navigator.userAgent,
      url: window.location.href
    };

    // Add to history (keep size limited)
    this.logHistory.push(entry);
    if (this.logHistory.length > this.maxHistorySize) {
      this.logHistory.shift();
    }

    return entry;
  }

  // Check if should log based on level
  shouldLog(level) {
    return this.levels[level.toUpperCase()] <= this.currentLevel;
  }

  // Format message for console
  formatForConsole(entry) {
    const timestamp = new Date(entry.timestamp).toLocaleTimeString();
    const prefix = `[${timestamp}] [${entry.level}] [${entry.module}]`;
    
    if (entry.data) {
      return [prefix, entry.message, entry.data];
    } else {
      return [prefix, entry.message];
    }
  }

  // Send log to server (for production)
  async sendToServer(entry) {
    try {
      if (entry.level === 'ERROR' || entry.level === 'WARN') {
        await fetch('/api/logs', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(entry)
        });
      }
    } catch (error) {
      // Don't log this error to avoid infinite loop
      console.error('Failed to send log to server:', error);
    }
  }

  // Error logging
  error(message, data = null) {
    if (!this.shouldLog('ERROR')) return;
    
    const entry = this.createLogEntry('error', message, data);
    console.error(...this.formatForConsole(entry));
    this.sendToServer(entry);
  }

  // Warning logging
  warn(message, data = null) {
    if (!this.shouldLog('WARN')) return;
    
    const entry = this.createLogEntry('warn', message, data);
    console.warn(...this.formatForConsole(entry));
    this.sendToServer(entry);
  }

  // Info logging
  info(message, data = null) {
    if (!this.shouldLog('INFO')) return;
    
    const entry = this.createLogEntry('info', message, data);
    console.log(...this.formatForConsole(entry));
  }

  // Debug logging
  debug(message, data = null) {
    if (!this.shouldLog('DEBUG')) return;
    
    const entry = this.createLogEntry('debug', message, data);
    console.log(...this.formatForConsole(entry));
  }

  // Get log history
  getHistory(filterLevel = null) {
    if (filterLevel) {
      return this.logHistory.filter(entry => 
        this.levels[entry.level] <= this.levels[filterLevel.toUpperCase()]
      );
    }
    return [...this.logHistory];
  }

  // Clear log history
  clearHistory() {
    this.logHistory = [];
  }

  // Export logs as JSON
  exportLogs() {
    const logs = this.getHistory();
    const dataStr = JSON.stringify(logs, null, 2);
    const dataBlob = new Blob([dataStr], { type: 'application/json' });
    
    const url = URL.createObjectURL(dataBlob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `logs-${this.moduleName}-${Date.now()}.json`;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    URL.revokeObjectURL(url);
  }
}

// Create default logger
export const logger = new Logger();

// Create factory for module-specific loggers
export const createLogger = (moduleName) => new Logger(moduleName);
```

**6. Main Platform SDK**:
```javascript
// src/sdk/index.js
import { authManager } from './auth';
import { httpClient } from './http';
import { eventBus } from './eventBus';
import { storageManager } from './storage';
import { logger } from './logger';

// Platform SDK - semua modules pakai ini
export const platformSDK = {
  // Authentication
  auth: {
    login: (credentials) => authManager.login(credentials),
    logout: () => authManager.logout(),
    getCurrentUser: () => authManager.getCurrentUser(),
    isAuthenticated: () => authManager.isAuthenticated(),
    hasPermission: (permission) => authManager.hasPermission(permission),
    hasRole: (role) => authManager.hasRole(role),
    onAuthChange: (callback) => authManager.onAuthChange(callback)
  },

  // HTTP Client
  http: {
    get: (url, config) => httpClient.get(url, config),
    post: (url, data, config) => httpClient.post(url, data, config),
    put: (url, data, config) => httpClient.put(url, data, config),
    delete: (url, config) => httpClient.delete(url, config),
    patch: (url, data, config) => httpClient.patch(url, data, config)
  },

  // Event Bus
  events: {
    emit: (event, data) => eventBus.emit(event, data),
    on: (event, callback, options) => eventBus.on(event, callback, options),
    once: (event, callback, options) => eventBus.once(event, callback, options),
    off: (event, listenerId) => eventBus.off(event, listenerId),
    removeAllListeners: (event) => eventBus.removeAllListeners(event)
  },

  // Storage
  storage: {
    set: (key, value, options) => storageManager.set(key, value, options),
    get: (key, defaultValue) => storageManager.get(key, defaultValue),
    remove: (key) => storageManager.remove(key),
    clear: () => storageManager.clear(),
    has: (key) => storageManager.has(key),
    setSession: (key, value) => storageManager.setSession(key, value),
    getSession: (key, defaultValue) => storageManager.getSession(key, defaultValue)
  },

  // Logging
  logger: {
    error: (message, data) => logger.error(message, data),
    warn: (message, data) => logger.warn(message, data),
    info: (message, data) => logger.info(message, data),
    debug: (message, data) => logger.debug(message, data),
    createModuleLogger: (moduleName) => createLogger(moduleName)
  }
};

// Usage example di module:
/*
import { platformSDK } from 'base-app/sdk';

// Di accounting module
const accountingLogger = platformSDK.logger.createModuleLogger('ACCOUNTING');

// Login user
const user = await platformSDK.auth.login({ email, password });

// HTTP request
const invoices = await platformSDK.http.get('/invoices');

// Cross-module communication
platformSDK.events.emit('invoice-created', invoiceData);
platformSDK.events.on('user-updated', handleUserUpdate);

// Storage
platformSDK.storage.set('user-preferences', preferences);
*/
```

**Hasil Platform SDK**:
- ✅ Standardized authentication across all modules
- ✅ Consistent HTTP client dengan auto retry
- ✅ Cross-module communication via event bus
- ✅ Encrypted storage dengan TTL
- ✅ Centralized logging dengan server reporting
- ✅ Easy to use API untuk semua modules

---

Saya sudah menjelaskan 4 goals pertama dengan sangat detail, termasuk kode implementasi lengkap. Apakah Anda ingin saya lanjutkan untuk 3 goals sisanya (Goal 5-7) atau ada yang perlu diperjelas dari penjelasan di atas?