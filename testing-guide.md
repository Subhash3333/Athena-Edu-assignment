# Comprehensive Testing Strategy & Test Suite

## 1. Testing Overview

This document outlines the complete testing strategy for the Global Numeral Systems Learning App, covering unit tests, integration tests, and end-to-end tests.

---

## 2. Unit Tests for Converters

### File: `backend/tests/test_converters.py`

```python
import pytest
from converters import (
    RomanNumeralConverter,
    BinaryConverter,
    MayaNumeralConverter,
    ConverterFactory
)

class TestRomanNumeralConverter:
    """Comprehensive tests for Roman numeral conversion"""
    
    @pytest.fixture
    def converter(self):
        return RomanNumeralConverter()
    
    def test_single_symbols(self, converter):
        """Test individual Roman numeral symbols"""
        assert converter.arabic_to_system(1) == "I"
        assert converter.arabic_to_system(5) == "V"
        assert converter.arabic_to_system(10) == "X"
        assert converter.arabic_to_system(50) == "L"
        assert converter.arabic_to_system(100) == "C"
        assert converter.arabic_to_system(500) == "D"
        assert converter.arabic_to_system(1000) == "M"
    
    def test_additive_combinations(self, converter):
        """Test additive principle (no subtraction)"""
        assert converter.arabic_to_system(2) == "II"
        assert converter.arabic_to_system(3) == "III"
        assert converter.arabic_to_system(6) == "VI"
        assert converter.arabic_to_system(7) == "VII"
        assert converter.arabic_to_system(8) == "VIII"
        assert converter.arabic_to_system(11) == "XI"
        assert converter.arabic_to_system(30) == "XXX"
    
    def test_subtractive_principle(self, converter):
        """Test subtractive principle (only I before V,X; X before L,C; C before D,M)"""
        assert converter.arabic_to_system(4) == "IV"
        assert converter.arabic_to_system(9) == "IX"
        assert converter.arabic_to_system(40) == "XL"
        assert converter.arabic_to_system(90) == "XC"
        assert converter.arabic_to_system(400) == "CD"
        assert converter.arabic_to_system(900) == "CM"
    
    def test_complex_numbers(self, converter):
        """Test complex multi-digit Roman numerals"""
        assert converter.arabic_to_system(1994) == "MCMXCIV"
        assert converter.arabic_to_system(2023) == "MMXXIII"
        assert converter.arabic_to_system(3749) == "MMMDCCXLIX"
        assert converter.arabic_to_system(58) == "LVIII"
        assert converter.arabic_to_system(444) == "CDXLIV"
    
    def test_reverse_conversion(self, converter):
        """Test converting Roman numerals back to Arabic"""
        assert converter.system_to_arabic("I") == 1
        assert converter.system_to_arabic("IV") == 4
        assert converter.system_to_arabic("MCMXCIV") == 1994
        assert converter.system_to_arabic("MMXXIII") == 2023
        assert converter.system_to_arabic("CDXLIV") == 444
    
    def test_explanation_generation(self, converter):
        """Test step-by-step explanation generation"""
        explanation = converter.get_explanation(1994)
        assert "1994" in explanation
        assert "MCMXCIV" in explanation
        assert "Step" in explanation or "×" in explanation
    
    def test_boundary_values(self, converter):
        """Test boundary conditions"""
        assert converter.arabic_to_system(1) == "I"
        assert converter.arabic_to_system(3999) == "MMMCMXCIX"
    
    def test_invalid_inputs(self, converter):
        """Test error handling for invalid inputs"""
        with pytest.raises(ValueError):
            converter.arabic_to_system(0)
        with pytest.raises(ValueError):
            converter.arabic_to_system(-5)
        with pytest.raises(ValueError):
            converter.arabic_to_system(4000)
        with pytest.raises(ValueError):
            converter.system_to_arabic("IIII")  # Invalid: 4 in a row
        with pytest.raises(ValueError):
            converter.system_to_arabic("VV")  # Invalid: V cannot be repeated
    
    def test_case_insensitivity(self, converter):
        """Test case handling"""
        assert converter.system_to_arabic("mcmxciv") == 1994
        assert converter.system_to_arabic("MCMXCIV") == 1994


class TestBinaryConverter:
    """Tests for binary conversion"""
    
    @pytest.fixture
    def converter(self):
        return BinaryConverter()
    
    def test_powers_of_two(self, converter):
        """Test conversion of powers of 2"""
        assert converter.arabic_to_system(1) == "1"
        assert converter.arabic_to_system(2) == "10"
        assert converter.arabic_to_system(4) == "100"
        assert converter.arabic_to_system(8) == "1000"
        assert converter.arabic_to_system(16) == "10000"
        assert converter.arabic_to_system(256) == "100000000"
    
    def test_composite_numbers(self, converter):
        """Test conversion of composite numbers"""
        assert converter.arabic_to_system(3) == "11"
        assert converter.arabic_to_system(5) == "101"
        assert converter.arabic_to_system(7) == "111"
        assert converter.arabic_to_system(15) == "1111"
        assert converter.arabic_to_system(255) == "11111111"
    
    def test_reverse_conversion(self, converter):
        """Test binary to decimal conversion"""
        assert converter.system_to_arabic("1") == 1
        assert converter.system_to_arabic("10") == 2
        assert converter.system_to_arabic("101") == 5
        assert converter.system_to_arabic("1111") == 15
        assert converter.system_to_arabic("11111111") == 255
    
    def test_zero_handling(self, converter):
        """Test zero conversion"""
        assert converter.arabic_to_system(0) == "0"
        assert converter.system_to_arabic("0") == 0
    
    def test_large_numbers(self, converter):
        """Test large number conversion"""
        assert converter.arabic_to_system(1024) == "10000000000"
        assert converter.system_to_arabic("10000000000") == 1024


class TestMayaNumeralConverter:
    """Tests for Mayan numeral conversion"""
    
    @pytest.fixture
    def converter(self):
        return MayaNumeralConverter()
    
    def test_single_digits(self, converter):
        """Test single digit conversions"""
        result = converter.arabic_to_system(1)
        assert "●" in result
        
        result = converter.arabic_to_system(5)
        assert "━" in result
    
    def test_base_twenty_grouping(self, converter):
        """Test base-20 grouping"""
        # Test 20 (first position in second level)
        result = converter.arabic_to_system(20)
        assert isinstance(result, str)
    
    def test_vigesimal_logic(self, converter):
        """Test vigesimal (base-20) logic"""
        result1 = converter.arabic_to_system(19)
        result20 = converter.arabic_to_system(20)
        assert result1 != result20


class TestConverterFactory:
    """Tests for converter factory"""
    
    def test_get_roman_converter(self):
        """Test factory creation of Roman converter"""
        converter = ConverterFactory.get_converter('roman')
        assert isinstance(converter, RomanNumeralConverter)
    
    def test_get_binary_converter(self):
        """Test factory creation of binary converter"""
        converter = ConverterFactory.get_converter('binary')
        assert isinstance(converter, BinaryConverter)
    
    def test_invalid_system(self):
        """Test error on invalid system"""
        with pytest.raises(ValueError):
            ConverterFactory.get_converter('invalid_system')
    
    def test_list_available_systems(self):
        """Test listing available systems"""
        systems = ConverterFactory.list_available_systems()
        assert 'roman' in systems
        assert 'binary' in systems
        assert len(systems) > 0
```

---

## 3. API Integration Tests

### File: `backend/tests/test_api.py`

```python
import pytest
from fastapi.testclient import TestClient
from main import app

@pytest.fixture
def client():
    return TestClient(app)

class TestConversionAPI:
    """Tests for conversion API endpoints"""
    
    def test_convert_roman_numeral(self, client):
        """Test converting to Roman numerals"""
        response = client.post(
            "/api/v1/convert",
            json={
                "number": 1994,
                "source_system": "arabic",
                "target_system": "roman"
            }
        )
        assert response.status_code == 200
        data = response.json()
        assert data["result"] == "MCMXCIV"
        assert data["original_number"] == 1994
        assert "explanation" in data
    
    def test_convert_binary(self, client):
        """Test converting to binary"""
        response = client.post(
            "/api/v1/convert",
            json={
                "number": 42,
                "source_system": "arabic",
                "target_system": "binary"
            }
        )
        assert response.status_code == 200
        assert response.json()["result"] == "101010"
    
    def test_invalid_source_system(self, client):
        """Test error handling for invalid source system"""
        response = client.post(
            "/api/v1/convert",
            json={
                "number": 42,
                "source_system": "invalid",
                "target_system": "roman"
            }
        )
        assert response.status_code == 400
    
    def test_invalid_target_system(self, client):
        """Test error handling for invalid target system"""
        response = client.post(
            "/api/v1/convert",
            json={
                "number": 42,
                "source_system": "arabic",
                "target_system": "invalid"
            }
        )
        assert response.status_code == 400
    
    def test_negative_number(self, client):
        """Test error handling for negative numbers"""
        response = client.post(
            "/api/v1/convert",
            json={
                "number": -5,
                "source_system": "arabic",
                "target_system": "roman"
            }
        )
        assert response.status_code == 400

class TestLibraryAPI:
    """Tests for numeral systems library endpoints"""
    
    def test_list_systems(self, client):
        """Test listing all numeral systems"""
        response = client.get("/api/v1/systems")
        assert response.status_code == 200
        assert isinstance(response.json(), list)
        assert len(response.json()) > 0
    
    def test_get_system_details(self, client):
        """Test getting details of a specific system"""
        response = client.get("/api/v1/systems/1")
        assert response.status_code == 200
        data = response.json()
        assert "name" in data
        assert "base_structure" in data
        assert "cultural_context" in data
    
    def test_pagination(self, client):
        """Test pagination of systems list"""
        response = client.get("/api/v1/systems?skip=0&limit=5")
        assert response.status_code == 200
        assert len(response.json()) <= 5

class TestPracticeAPI:
    """Tests for practice problems endpoints"""
    
    def test_list_problems(self, client):
        """Test listing practice problems"""
        response = client.get("/api/v1/problems")
        assert response.status_code == 200
        assert isinstance(response.json(), list)
    
    def test_filter_by_difficulty(self, client):
        """Test filtering problems by difficulty"""
        response = client.get("/api/v1/problems?difficulty=easy")
        assert response.status_code == 200
    
    def test_get_problem_details(self, client):
        """Test getting a specific problem"""
        response = client.get("/api/v1/problems/1")
        assert response.status_code == 200
        data = response.json()
        assert "problem_statement" in data
        assert "difficulty_level" in data
    
    def test_get_hint(self, client):
        """Test getting hints for a problem"""
        response = client.get("/api/v1/problems/1/hint?hint_number=1")
        assert response.status_code == 200
```

---

## 4. Frontend Component Tests

### File: `frontend/src/__tests__/ConversionPanel.test.tsx`

```typescript
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { ConversionPanel } from '../components/Converter/ConversionPanel';
import * as api from '../services/api';

jest.mock('../services/api');

describe('ConversionPanel', () => {
    const mockSystems = [
        { id: 1, name: 'Roman', base_structure: 10 },
        { id: 2, name: 'Binary', base_structure: 2 }
    ];

    beforeEach(() => {
        jest.clearAllMocks();
    });

    test('renders input fields and button', () => {
        render(<ConversionPanel availableSystems={mockSystems} />);
        
        expect(screen.getByLabelText(/Enter Arabic Numeral/i)).toBeInTheDocument();
        expect(screen.getByLabelText(/Target System/i)).toBeInTheDocument();
        expect(screen.getByRole('button', { name: /Convert/i })).toBeInTheDocument();
    });

    test('handles number input', () => {
        render(<ConversionPanel availableSystems={mockSystems} />);
        
        const input = screen.getByLabelText(/Enter Arabic Numeral/i) as HTMLInputElement;
        fireEvent.change(input, { target: { value: '42' } });
        
        expect(input.value).toBe('42');
    });

    test('displays conversion result', async () => {
        const mockResponse = {
            result: 'XLII',
            explanation: 'Step-by-step...',
            step_by_step: ['Step 1', 'Step 2']
        };

        (api.convertNumber as jest.Mock).mockResolvedValue(mockResponse);

        render(<ConversionPanel availableSystems={mockSystems} />);
        
        const input = screen.getByLabelText(/Enter Arabic Numeral/i);
        fireEvent.change(input, { target: { value: '42' } });
        
        const button = screen.getByRole('button', { name: /Convert/i });
        fireEvent.click(button);

        await waitFor(() => {
            expect(screen.getByText('XLII')).toBeInTheDocument();
        });
    });

    test('shows error for invalid input', async () => {
        render(<ConversionPanel availableSystems={mockSystems} />);
        
        const input = screen.getByLabelText(/Enter Arabic Numeral/i);
        fireEvent.change(input, { target: { value: '-5' } });
        
        const button = screen.getByRole('button', { name: /Convert/i });
        fireEvent.click(button);

        await waitFor(() => {
            expect(screen.getByText(/positive number/i)).toBeInTheDocument();
        });
    });
});
```

---

## 5. Test Execution

### Run All Tests

```bash
# Backend tests
cd backend
pytest tests/ -v --cov=. --cov-report=html

# Frontend tests
cd frontend
npm test -- --coverage

# Integration tests
pytest tests/integration/ -v
```

### CI/CD Integration (GitHub Actions)

Create `.github/workflows/test.yml`:

```yaml
name: Tests

on: [push, pull_request]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:13
        env:
          POSTGRES_PASSWORD: password
          POSTGRES_DB: test_db
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

    steps:
    - uses: actions/checkout@v2
    - uses: actions/setup-python@v2
      with:
        python-version: '3.9'
    
    - run: pip install -r backend/requirements.txt
    - run: cd backend && pytest tests/ -v --cov

  frontend-tests:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    - uses: actions/setup-node@v2
      with:
        node-version: '18'
    
    - run: cd frontend && npm install
    - run: cd frontend && npm test -- --coverage
```

---

## Coverage Goals

- **Backend**: 85%+ code coverage
- **Frontend**: 80%+ component coverage
- **API**: 100% endpoint coverage
- **Converters**: 95%+ accuracy testing

---

This comprehensive testing suite ensures reliability and quality across all components of the application.
