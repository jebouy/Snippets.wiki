export type ISearchServiceProps = {
    /**
     * Sets Array of JSON object to filter
     * @default []
     */
    data: Array<any>;

    /**
     * Specifies array of fields need to filter for the provided data
     * Each attributes are treated as OR logical opertation for the purpose of filtering.
     * @default []
     */
    attributes?: Array<string>;

    /**
     * Set filter text to filter the data
     * @default undefined
     */
    text?: string;

    /**
     * Set parent key to search and filter inner collection
     * @default undefined
     */
    parentKey?: string;
};
