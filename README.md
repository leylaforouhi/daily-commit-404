
import json
from pathlib import Path

DATA_FILE = Path("courses.json")

def load_courses():
    if DATA_FILE.exists():
        try:
            return json.loads(
                DATA_FILE.read_text(encoding="utf-8")
            )
        except json.JSONDecodeError:
            return []
    return []

def save_courses(courses):
    DATA_FILE.write_text(
        json.dumps(courses, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )

def add_course(courses):
    name = input("Course name: ").strip()
    instructor = input("Instructor: ").strip()

    try:
        sessions = int(input("Number of sessions: "))
        duration = float(input("Duration per session (hours): "))

        if not name or not instructor:
            print("Names cannot be empty.")
            return

        if sessions <= 0 or duration <= 0:
            print("Values must be positive.")
            return

        courses.append({
            "name": name,
            "instructor": instructor,
            "sessions": sessions,
            "duration": duration,
            "total_hours": sessions * duration
        })

        save_courses(courses)
        print("Course added successfully.")

    except ValueError:
        print("Invalid numeric value.")

def show_report(courses):
    if not courses:
        print("No courses registered.")
        return

    total_hours = sum(c["total_hours"] for c in courses)
    total_sessions = sum(c["sessions"] for c in courses)
    longest = max(courses, key=lambda c: c["total_hours"])

    print("\n--- Education Report ---")

    for course in courses:
        print(
            f"{course['name']} | "
            f"Instructor: {course['instructor']} | "
            f"Sessions: {course['sessions']} | "
            f"Hours: {course['total_hours']:.2f}"
        )

    print(f"\nTotal courses: {len(courses)}")
    print(f"Total sessions: {total_sessions}")
    print(f"Total learning hours: {total_hours:.2f}")
    print(f"Longest course: {longest['name']}")

def main():
    courses = load_courses()

    while True:
        print("\n1. Add course")
        print("2. Show report")
        print("3. Exit")

        choice = input("Choose: ")

        if choice == "1":
            add_course(courses)
        elif choice == "2":
            show_report(courses)
        elif choice == "3":
            break
        else:
            print("Invalid choice.")

if __name__ == "__main__":
    main()
