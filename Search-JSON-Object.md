/* eslint-disable @typescript-eslint/no-unsafe-return */
/* eslint-disable no-plusplus */
/* eslint-disable @typescript-eslint/no-unsafe-assignment */
/* eslint-disable @typescript-eslint/no-unsafe-call */
/* eslint-disable @typescript-eslint/no-unsafe-member-access */
/* eslint-disable no-restricted-syntax */
import { CoreLogger } from 'typescript-logging';
import { ISearchServiceProps } from './searchService.types';
import { createLogger } from '../../utils/config/LogConfig';

/** creating a logger with the category for searchService  */
const logger: CoreLogger = createLogger('searchService');

function matchValue(value: any, valueToMatch: string): boolean {
    // value can be an Array or value type

    // Exact match eg "value to filter"
    const regexMatch = valueToMatch.match(/^"[^"]*"$/);
    if (regexMatch) {
        const regex = new RegExp(`\\b${valueToMatch.toLowerCase().replace(/"/g, '')}\\b`);
        if (Array.isArray(value)) {
            // eslint-disable-next-line @typescript-eslint/no-unsafe-argument
            return value.some((x) => x !== undefined && regex.test(x.toLowerCase()));
        }
        // eslint-disable-next-line @typescript-eslint/no-unsafe-argument
        return regex.test(value.toLowerCase());
    }

    // OR match eg: "value1" OR "value2"
    const orMatch = valueToMatch.match(/^(".*") OR (".*")$/);
    if (orMatch) {
        if (Array.isArray(value)) {
            return value.some(
                (x) =>
                    (x !== undefined &&
                        matchValue(value.toString().toLowerCase(), orMatch[1].replace(/"/g, '').toLowerCase())) ||
                    matchValue(value.toString().toLowerCase(), orMatch[2].replace(/"/g, '').toLowerCase())
            );
        }

        return (
            matchValue(value.toLowerCase(), orMatch[1].replace(/"/g, '').toLowerCase()) ||
            matchValue(value.toLowerCase(), orMatch[2].replace(/"/g, '').toLowerCase())
        );
    }

    // And Match eg: "value1" AND "value2"
    const andMatch = valueToMatch.match(/^(".*") AND (".*")$/);
    if (andMatch) {
        if (Array.isArray(value)) {
            return value.some(
                (x) =>
                    x !== undefined &&
                    matchValue(value.toString().toLowerCase(), andMatch[1].replace(/"/g, '').toLowerCase()) &&
                    matchValue(value.toString().toLowerCase(), andMatch[2].replace(/"/g, '').toLowerCase())
            );
        }
        return (
            matchValue(value.toLowerCase(), andMatch[1].replace(/"/g, '').toLowerCase()) &&
            matchValue(value, andMatch[2].replace(/"/g, '').toLowerCase())
        );
    }

    // Contains check or default check
    if (Array.isArray(value))
        return value.some((x) => x !== undefined && x.toString().toLowerCase().includes(valueToMatch?.toLowerCase()));

    return value.toLowerCase().includes(valueToMatch.toLowerCase());
}

function filterJsonObject(jsonObject: any, searchKeys: string[], valueToFilter: string): any {
    const matched: Array<boolean> = [];

    searchKeys.forEach((searchKey) => {
        const keys = searchKey.split('.');
        let value = jsonObject;

        for (const key of keys) {
            if (Array.isArray(value)) {
                value = value
                    .filter((x) => x !== undefined)
                    .flatMap((v) => (Object.prototype.hasOwnProperty.call(v, key) ? v[key] : ''));
            } else {
                if (!Object.prototype.hasOwnProperty.call(value, key)) {
                    value = '__key_not_found';
                    break;
                }

                value = value[key];
            }
        }
        if (value === '__key_not_found') {
            return;
        }

        if (value === undefined) {
            return;
        }
        const matchedValue = matchValue(value, valueToFilter);
        matched.push(matchedValue);
    });

    return matched.some((x) => x === true) ? jsonObject : null;
}

function filterJsonArray(
    jsonArray: Array<any>,
    searchKeys: string[],
    valueToFilter: string,
    parentKey?: string
): Array<any> {
    const filteredJsonArray: Array<any> = [];

    jsonArray.forEach((jsonObject) => {
        if (parentKey && jsonObject[parentKey] && Array.isArray(jsonObject[parentKey])) {
            const filteredChildObjects = filterJsonArray(
                jsonObject[parentKey] as Array<any>,
                searchKeys,
                valueToFilter
            );
            if (filteredChildObjects.length > 0) {
                filteredJsonArray.push({
                    ...jsonObject,
                    [parentKey]: filteredChildObjects,
                });
            }
        } else {
            const filteredObject = filterJsonObject(jsonObject, searchKeys, valueToFilter);
            if (filteredObject) {
                filteredJsonArray.push(filteredObject);
            }
        }
    });

    return filteredJsonArray;
}

export const searchArray = (props: ISearchServiceProps): Array<any> => {
    if (!Array.isArray(props.data) || props.text === undefined || props.attributes === undefined) return props.data;
    if (props.text.trim() === '') return [];

    let searchAttributes = props.attributes;
    let valueToSearch = props.text;
    const enableLogging = false;
    // added for logging
    const start = performance.now();

    // Preprocessing searchAttributes and valueToSearch  for attribute query command  eg attributeName:"search text"
    const regexSearchAttributeMatch = props.text.match(/[^:"\s]+:[ ]*"[^"]+"/);
    if (regexSearchAttributeMatch) {
        const valueArray = props.text.split(':');
        if (valueArray.length === 2) {
            searchAttributes = [valueArray[0]];
            valueToSearch = valueArray[1].replace(/"/g, '');
        }
    }

    const searchResult = filterJsonArray(props.data, searchAttributes, valueToSearch, props.parentKey);

    // added for logging
    const end = performance.now();
    if (enableLogging) logger.info(`Time taken to execute search: ${end - start}ms`);

    return searchResult;
};
