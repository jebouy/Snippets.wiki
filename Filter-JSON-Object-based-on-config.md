/* eslint-disable no-param-reassign */
/* eslint-disable @typescript-eslint/no-unsafe-return */
/* eslint-disable @typescript-eslint/no-unsafe-argument */
/* eslint-disable no-restricted-syntax */
/* eslint-disable @typescript-eslint/no-unsafe-call */
/* eslint-disable @typescript-eslint/no-unsafe-member-access */
/* eslint-disable @typescript-eslint/no-unsafe-assignment */
import { CoreLogger } from 'typescript-logging';
import { deepCopy } from '../utilities';
import { createLogger } from '../../utils/config/LogConfig';

/** creating a logger with the category for filterService  */
const logger: CoreLogger = createLogger('filterService');
/**
 * @param data  Accepts Json Array Object
 * @param filterServiceAttributes  Accepts IFilterServiceAttribute
 */
export type IFilterProps = {
    data: Array<any>; // data to filter
    filterServiceAttributes: Array<IFilterServiceAttribute>;
};
/**
 * @param comparisonOperator  pass opertators to compare the value  'custom', 'startsWith','endsWith','equalTo','notEqual','contains','doesNotContain','greaterThan','lessThan','isEmpty','notEmpty'
 * @param value  value to filter
 * @param filterKey  filter key accepts name for the key to be filtered, type as datatype and provide format for date.
 * @param parentKey  filter inner array records based on the supplied key
 * @param operation  Invoke this action if any custom opertation use want to perform
 */
export type IFilterServiceAttribute = {
    comparisonOperator: IComparisonOperator;
    value: IFilterValueType;
    filterKey?: IFilterKey;
    parentKey?: string;
    operation?: (data: Array<unknown>, value: IFilterValueType) => Array<unknown>;
};
/**
 * Filter value can be string , number, boolean or date
 */
export type IFilterValueType = string | number | boolean | Date;
/**
 * operational comparator
 */
export type IComparisonOperator =
    | 'custom'
    | 'startsWith'
    | 'endsWith'
    | 'equalTo'
    | 'notEqual'
    | 'contains'
    | 'doesNotContain'
    | 'greaterThan'
    | 'greaterThanOrEqual'
    | 'lessThan'
    | 'lessThanOrEqual'
    | 'isEmpty'
    | 'notEmpty';
/**
 * Filter Key accepts key as name, type as datatype of field, provide format for date
 */
export type IFilterKey = {
    name: string; // Filter key name can be key1.key2
    type: 'string' | 'number' | 'boolean' | 'date';
    format?: string;
};

class Filter {
    public filterData(props: IFilterProps): Array<any> {
        const filterAttribute = props.filterServiceAttributes[0];
        const enableLogging = false;
        // Custom Filter
        if (filterAttribute.comparisonOperator === 'custom' && filterAttribute.operation) {
            return filterAttribute.operation(props.data, filterAttribute.value);
        }

        let start = performance.now();
        const data = filterAttribute.parentKey === undefined ? props.data : deepCopy(props.data);
        let end = performance.now();
        if (enableLogging) logger.info(`Time taken to execute deepCopy: ${end - start}ms`);

        start = performance.now();
        const filteredData = this.filterJsonArray(
            data,
            filterAttribute.value,
            filterAttribute.filterKey,
            filterAttribute.parentKey,
            filterAttribute.comparisonOperator
        );
        end = performance.now();
        if (enableLogging) logger.info(`Time taken to execute filterJsonArray: ${end - start}ms`);

        return filteredData;
    }

    /**
     * Filter JSON Array
     * @param jsonArray
     * @param valueToFilter
     * @param fieldKey
     * @param parentKey
     * @param comparisonFilter
     * @returns
     */
    private filterJsonArray(
        jsonArray: Array<any>,
        valueToFilter: IFilterValueType,
        fieldKey?: IFilterKey,
        parentKey?: string,
        comparisonFilter?: IComparisonOperator
    ): Array<any> {
        // If parentKey is not defined, filter entire JSON array
        if (!parentKey) {
            return jsonArray.filter((item) => this.filterItem(item, valueToFilter, fieldKey, comparisonFilter));
        }

        // Otherwise, filter based on the parent key
        return jsonArray.filter((item) => {
            const nestedItems = this.extractNestedItems(item, parentKey);
            const filteredNestedItems = nestedItems.filter((nestedItem) =>
                this.filterItem(nestedItem, valueToFilter, fieldKey, comparisonFilter)
            );

            if (filteredNestedItems.length > 0) {
                // parentkey with dot not supported
                item[parentKey] = filteredNestedItems;
                return true;
            }

            return false;
        });
    }

    /**
     * Extract nested item based on parentkey
     * @param item
     * @param parentKey
     * @returns
     */

    private extractNestedItems(item: any, parentKey: string): Array<any> {
        const nestedItems: Array<any> = [];

        const keys = parentKey.split('.');
        let currentObject = item;
        for (let i = 0; i < keys.length; i++) {
            const key = keys[i];

            if (Array.isArray(currentObject[key])) {
                currentObject[key].forEach((nestedItem: any) => {
                    nestedItems.push(nestedItem);
                });
            } else {
                currentObject = currentObject[key];
                if (i === keys.length - 1) {
                    if (Array.isArray(currentObject)) {
                        currentObject.forEach((nestedItem) => {
                            nestedItems.push(nestedItem);
                        });
                    } else {
                        nestedItems.push(currentObject);
                    }
                }
            }
        }

        return nestedItems;
    }

    /**
     * extract fieldvalue based on the supplied key
     * @param item
     * @param keyPath
     * @returns
     */

    private extractFieldValue(item: any, keyPath: string): any {
        const keys = keyPath.split('.');
        let currentValue = item;

        for (const key of keys) {
            if (Array.isArray(currentValue)) {
                const nestedValues = [];

                for (const nestedValue of currentValue) {
                    const nestedItem = this.extractFieldValue(nestedValue, key);
                    nestedValues.push(nestedItem);
                }

                currentValue = nestedValues;
            } else if (Object.prototype.hasOwnProperty.call(currentValue, key)) {
                currentValue = currentValue[key];
            } else if (!Object.prototype.hasOwnProperty.call(currentValue, key) && key === keys[keys.length - 1])
                currentValue = '__key_not_found_';
        }

        return currentValue;
    }
    /**
     * Comparison Operator implementation
     * @param fieldValue fieldValue can be array or single value
     * @param valueToFilter
     * @returns
     */

    private greaterThan(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value > valueToFilter);
        return fieldValue > valueToFilter;
    }

    private greaterThanOrEqual(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value >= valueToFilter);
        return fieldValue > valueToFilter;
    }

    private lessThan(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value < valueToFilter);
        return fieldValue < valueToFilter;
    }

    private lessThanOrEqual(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value <= valueToFilter);
        return fieldValue < valueToFilter;
    }

    private equalTo(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value === valueToFilter);
        return fieldValue === valueToFilter;
    }

    private notEqual(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value !== valueToFilter);
        return fieldValue !== valueToFilter;
    }

    private startsWith(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value.startsWith(valueToFilter));
        return fieldValue.startsWith(valueToFilter);
    }

    private endsWith(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value.endsWith(valueToFilter));
        return fieldValue.endsWith(valueToFilter);
    }

    private contains(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value.includes(valueToFilter));
        return fieldValue.includes(valueToFilter);
    }

    private doesNotContain(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue)) return fieldValue.every((value) => !value.includes(valueToFilter));
        return !fieldValue.includes(valueToFilter);
    }

    private isEmpty(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue))
            return fieldValue.every(
                (value) => !value || value === null || value === '' || (value && value.toString().trim() === '')
            );

        return (
            !fieldValue ||
            fieldValue === null ||
            fieldValue === '' ||
            (fieldValue && fieldValue.toString().trim() === '')
        );
    }

    private notEmpty(fieldValue: any, valueToFilter: IFilterValueType): boolean {
        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value || value.length > 0);
        return fieldValue || fieldValue.length > 0;
    }

    /**
     * Filter Item based on the supplied key
     * @param item
     * @param valueToFilter
     * @param fieldKey
     * @param comparisonFilter
     * @returns
     */
    private filterItem(
        item: any,
        valueToFilter: IFilterValueType,
        fieldKey?: IFilterKey,
        comparisonFilter?: IComparisonOperator
    ): boolean {
        if (!fieldKey) return false;

        let fieldValue = this.extractFieldValue(item, fieldKey.name);
        // Handling optional fields
        if (fieldValue === '__key_not_found_') return false;

        switch (fieldKey.type) {
            case 'date': {
                if (Array.isArray(fieldValue)) fieldValue = fieldValue.map((x) => new Date(x));
                else fieldValue = new Date(fieldValue);

                switch (comparisonFilter) {
                    case 'greaterThan':
                        return this.greaterThan(fieldValue, valueToFilter);
                    case 'lessThan':
                        return this.lessThan(fieldValue, valueToFilter);
                    case 'greaterThanOrEqual':
                        return this.greaterThanOrEqual(fieldValue, valueToFilter);
                    case 'lessThanOrEqual':
                        return this.lessThanOrEqual(fieldValue, valueToFilter);
                    default:
                        if (Array.isArray(fieldValue))
                            return fieldValue.some((value) => value.includes((valueToFilter as Date).toISOString()));
                        return (valueToFilter as Date).toISOString().includes(fieldValue);
                }
            }
            case 'boolean': {
                if (Array.isArray(fieldValue)) fieldValue = fieldValue.map((x) => x as boolean);
                else fieldValue = fieldValue as boolean;

                switch (comparisonFilter) {
                    case 'equalTo':
                        return this.equalTo(fieldValue, valueToFilter);
                    case 'notEqual':
                        return this.notEqual(fieldValue, valueToFilter);
                    default:
                        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value === valueToFilter);
                        return fieldValue === valueToFilter;
                }
            }
            case 'number': {
                if (Array.isArray(fieldValue)) fieldValue = fieldValue.map((x) => parseFloat(x));
                else fieldValue = parseFloat(fieldValue);

                switch (comparisonFilter) {
                    case 'greaterThan':
                        return this.greaterThan(fieldValue, valueToFilter);
                    case 'lessThan':
                        return this.lessThan(fieldValue, valueToFilter);
                    case 'greaterThanOrEqual':
                        return this.greaterThanOrEqual(fieldValue, valueToFilter);
                    case 'lessThanOrEqual':
                        return this.lessThanOrEqual(fieldValue, valueToFilter);
                    default:
                        if (Array.isArray(fieldValue)) return fieldValue.some((value) => value === valueToFilter);
                        return fieldValue === valueToFilter;
                }
            }

            case 'string': {
                if (Array.isArray(fieldValue)) fieldValue = fieldValue.map((x: string) => x.toLowerCase());
                else fieldValue = (fieldValue as string).toLowerCase();
                valueToFilter = (valueToFilter as string).toLowerCase();

                switch (comparisonFilter) {
                    case 'startsWith':
                        return this.startsWith(fieldValue, valueToFilter);
                    case 'endsWith':
                        return this.endsWith(fieldValue, valueToFilter);
                    case 'equalTo':
                        return this.equalTo(fieldValue, valueToFilter);
                    case 'notEqual':
                        return this.notEqual(fieldValue, valueToFilter);
                    case 'contains':
                        return this.contains(fieldValue, valueToFilter);
                    case 'doesNotContain':
                        return this.doesNotContain(fieldValue, valueToFilter);
                    case 'greaterThan':
                        return this.greaterThan(fieldValue, valueToFilter);
                    case 'lessThan':
                        return this.lessThan(fieldValue, valueToFilter);
                    case 'greaterThanOrEqual':
                        return this.greaterThanOrEqual(fieldValue, valueToFilter);
                    case 'lessThanOrEqual':
                        return this.lessThanOrEqual(fieldValue, valueToFilter);
                    case 'isEmpty':
                        return this.isEmpty(fieldValue, valueToFilter);
                    case 'notEmpty':
                        return this.notEmpty(fieldValue, valueToFilter);
                    default:
                        return fieldValue === valueToFilter;
                }
            }
            default:
                return false;
        }
    }
}

export default Filter;
