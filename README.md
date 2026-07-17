def uppercase_decorator(func):
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)
        return result.upper()   # Convert result to uppercase
    return wrapper


class Report:
    def __init__(self, title):
        self.title = title

    @classmethod
    def from_template(cls, template):
        return cls(template)

    def __str__(self):
        return f"Report Title: {self.title}"

    @uppercase_decorator
    def generate(self):
        return f"This is the report: {self.title}"


# Creating objects
report1 = Report("Annual Report")
report2 = Report.from_template("Monthly Report")

# Displaying reports
print(report1)
print(report1.generate())

print(report2)
print(report2.generate())
