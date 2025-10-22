# TaxBot

**TaxBot** is a simple yet powerful **Python-based tax calculator** that computes tax based on different income slabs.  
It’s designed for students and beginners who want to understand how conditional logic works in Python using real-world examples.

---

##  Features
- Calculates income tax automatically based on defined slabs  
- Uses `if-elif-else` conditional logic  
- Beginner-friendly and easy to modify  
- Clean and readable code structure  

---

## 🧮 Tax Rules
| Income Range (PKR) | Tax Rate |
|---------------------|----------|
| 100,000 and above   | 30%      |
| 50,000 – 99,999     | 15%      |
| 40,000 – 49,999     | 12%      |
| 30,000 – 39,999     | 10%      |
| 25,000 – 29,999     | 7.5%     |
| 20,000 – 24,999     | 5%       |
| Below 20,000        | 0%       |

---

##  Code Example

```python
def tax_calculator(amount):
    if amount >= 100000:
        tax = amount * 0.30
    elif amount >= 50000:
        tax = amount * 0.15
    elif amount >= 40000:
        tax = amount * 0.12
    elif amount >= 30000:
        tax = amount * 0.10
    elif amount >= 25000:
        tax = amount * 0.075
    elif amount >= 20000:
        tax = amount * 0.05
    else:
        tax = amount * 0.0
    print(f"Tax on amount {amount} PKR is {tax} PKR")

# Example usage
tax_calculator(120000)
