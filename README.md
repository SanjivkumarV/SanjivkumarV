import logging
import re
import shutil
import sys
from pathlib import Path

# Configure structured logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
logger = logging.getLogger(__name__)


def copy_banner_asset(source: Path, destination: Path) -> None:
    """Copies the banner image to a clean repository-ready filename."""
    if not source.exists():
        raise FileNotFoundError(f"Source banner image not found at: {source}")

    shutil.copy2(source, destination)
    logger.info(
        f"Banner asset prepared: {destination} ({destination.stat().st_size:,} bytes)"
    )


def update_readme_header(readme_path: Path, banner_filename: str) -> None:
    """Removes legacy typing SVG if present and prepends the profile banner cleanly."""
    if not readme_path.exists():
        raise FileNotFoundError(f"README file not found at: {readme_path}")

    content = readme_path.read_text(encoding="utf-8")

    # 1. Remove earlier animated typing SVG block safely using regex
    typing_svg_pattern = re.compile(
        r'<a\s+href="https://git\.io/typing-svg"[^>]*>.*?</a>\s*',
        re.DOTALL | re.IGNORECASE,
    )
    content, removed_count = typing_svg_pattern.subn("", content)
    if removed_count:
        logger.info("Removed legacy typing SVG block from README.")

    # 2. Construct the Markdown banner block
    banner_block = (
        '<div align="center">\n\n'
        f"![Sanjiv Kumar - Senior Azure DevOps Engineer](./{banner_filename})\n\n"
        "</div>\n\n"
    )

    target_heading = "# Hi, I'm Sanjiv Kumar 👋"

    # 3. Ensure idempotency (avoid adding duplicate banners if script runs twice)
    if f"./{banner_filename}" in content:
        logger.warning("Banner reference already exists in README. Skipping insertion.")
    elif target_heading in content:
        content = content.replace(target_heading, f"{banner_block}{target_heading}", 1)
        logger.info("Prepended profile banner before the main heading.")
    else:
        logger.warning(
            f"Target heading '{target_heading}' not found. Prepending banner to top of file."
        )
        content = f"{banner_block}{content}"

    readme_path.write_text(content, encoding="utf-8")
    logger.info(
        f"Successfully updated README: {readme_path} ({readme_path.stat().st_size:,} bytes)"
    )


def main() -> None:
    """Main execution pipeline for updating GitHub profile assets."""
    base_dir = Path("/mnt/data")
    readme_file = base_dir / "README.md"
    source_image = base_dir / "a_wide_polished_devops_tech_profile_banner_image.png"
    target_banner = base_dir / "devops-profile-banner.png"

    try:
        copy_banner_asset(source=source_image, destination=target_banner)
        update_readme_header(
            readme_path=readme_file, banner_filename=target_banner.name
        )
        logger.info("Profile asset update completed successfully.")
    except FileNotFoundError as err:
        logger.error(f"Missing required file: {err}")
        sys.exit(1)
    except Exception as err:
        logger.exception(f"Unexpected error occurred during execution: {err}")
        sys.exit(1)


if __name__ == "__main__":
    main()
