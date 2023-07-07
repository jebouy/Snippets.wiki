export const ResultItem: FunctionComponent<IResultItemProps> = ({ primaryText, secondaryText, highlight, highlightValue }) => {
    const styles = useStyles();
    let primary = primaryText;
    if (highlight && highlightValue) {
        primary = (primaryText ?? '').replace(
            new RegExp(highlightValue, 'gi'),
            (match) => `<mark>${match}</mark>`
        )
    }

    let secondary = secondaryText;
    if (highlight && highlightValue) {
        secondary = (secondaryText ?? '').replace(
            new RegExp(highlightValue, 'gi'),
            (match) => `<mark>${match}</mark>`
        )
    }

    return (
        <div className={styles.row}>
            <div className={styles.containerText}>
                <div className={styles.primaryText} dangerouslySetInnerHTML={{
                    __html: primary ?? '',
                }} />
                <div className={styles.secondaryText} dangerouslySetInnerHTML={{
                    __html: secondary ?? '',
                }} />
            </div>
        </div>
    );
};
