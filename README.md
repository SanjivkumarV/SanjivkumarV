from pathlib import Path

readme_path = Path("/mnt/data/README.md")
image_path = Path("/mnt/data/a_wide_polished_devops_tech_profile_banner_image.png")
banner_path = Path("/mnt/data/devops-profile-banner.png")

# Keep a simple filename that is easy to upload to the GitHub repository.
banner_path.write_bytes(image_path.read_bytes())

readme = readme_path.read_text(encoding="utf-8")
banner_md = """<div align="center">

![Sanjiv Kumar - Senior Azure DevOps Engineer](./devops-profile-banner.png)

</div>

"""
# Replace an earlier animated typing intro if present, and place the banner first.
typing_start = '<a href="https://git.io/typing-svg">'
if typing_start in readme:
    start = readme.index(typing_start)
    end_marker = '</a>'
    end = readme.index(end_marker, start) + len(end_marker)
    readme = readme[:start] + readme[end:]
readme = readme.replace("# Hi, I'm Sanjiv Kumar 👋", banner_md + "# Hi, I'm Sanjiv Kumar 👋", 1)
readme_path.write_text(readme, encoding="utf-8")

print("Updated README and prepared banner image.")
print(f"README: {readme_path} ({readme_path.stat().st_size} bytes)")
print(f"Banner: {banner_path} ({banner_path.stat().st_size} bytes)")
