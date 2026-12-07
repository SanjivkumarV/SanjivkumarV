from pathlib import Path

path = Path("/mnt/data/README.md")
readme = path.read_text(encoding="utf-8")

old_header = """<div align="center">

# Hi, I'm Sanjiv Kumar 👋

### Senior Azure DevOps Engineer | Azure Cloud | Terraform | CI/CD | DevSecOps

Vadodara, Gujarat, India

[LinkedIn](https://linkedin.com/in/sanjiv-kumar-837701444) · [Email](mailto:sanjivkumar10081988@gmail.com)

</div>"""

new_header = """<div align="center">

# Hi, I'm Sanjiv Kumar 👋

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1100&color=2F81F7&center=true&vCenter=true&width=760&lines=Senior+Azure+DevOps+Engineer;Azure+%7C+Terraform+%7C+CI%2FCD;Infrastructure+as+Code+%7C+DevSecOps;Automating+Secure+and+Scalable+Cloud+Platforms" alt="Animated typing introduction" />
</a>

Vadodara, Gujarat, India

[LinkedIn](https://linkedin.com/in/sanjiv-kumar-837701444) · [Email](mailto:sanjivkumar10081988@gmail.com)

</div>

---"""

if old_header in readme:
    readme = readme.replace(old_header, new_header, 1)
else:
    # Safe fallback: add animation immediately after the first H1.
    marker = "# Hi, I'm Sanjiv Kumar 👋"
    animation = """
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1100&color=2F81F7&center=true&vCenter=true&width=760&lines=Senior+Azure+DevOps+Engineer;Azure+%7C+Terraform+%7C+CI%2FCD;Infrastructure+as+Code+%7C+DevSecOps;Automating+Secure+and+Scalable+Cloud+Platforms" alt="Animated typing introduction" />
</a>
"""
    readme = readme.replace(marker, marker + "\n" + animation, 1)

# Add a compact animated divider/banner under the intro, using a remotely hosted SVG.
readme = readme.replace(
    "## 👨‍💻 About Me",
    """## ⚡ DevOps Focus

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=gradient" alt="Animated gradient divider" width="100%" />
</div>

## 👨‍💻 About Me""",
    1
)

path.write_text(readme, encoding="utf-8")
print(f"Updated: {path} ({path.stat().st_size} bytes)")
