# Score utility
Python 3.10+; standard library only. Run from project root.
Run: python app.py
Existing checks: python checks.py
Regression: python regression_check.py (complete expected-value skeleton first)
TODO: 
Actual problem: the total score for each isn't added properly this adding all students total for each each iteration
Cause: the variable total was initialized with 0 outside the outer loop
fix: When the total variable as 0 inside the outer loop so that each student's scores are added seperately
commands: 
in checks.py: 
print("PASS reversed-order structure and input preservation (totals need regression coverage)")
print("Existing checks passed")
          
in regression_check.py:
print("PASS paired totals:", actual)
print("PASS reversed-order totals:", [10, 30])
          
in app.py
print("Input:", students)
print("Expected:", [30, 10])
print("Actual:", total_scores(students))


             


 